---
# SPDX-FileCopyrightText: 2025-2026 Arcangelo Massari <arcangelo.massari@unibo.it>
#
# SPDX-License-Identifier: CC-BY-4.0

jupytext:
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

(ch-lab-07)=
# Algorithm exercises: divide-and-conquer and dynamic programming

```{admonition} Learning objectives
:class: tip
By the end of this lab, you will be able to:
- Tell simple recursion from divide-and-conquer
- Write a divide-and-conquer function by following its four steps
- Store the solutions of sub-problems in a dictionary and reuse them
- Apply recursion to the nodes of a tree
```

---

## Part 1: Divide-and-conquer

In {ref}`ch-divide-and-conquer`, you learned about the **divide-and-conquer** (D&C) approach. Now it is time to apply it. D&C is a form of recursion made of four steps:

1. **Base case**: solve the problem directly when the input is small enough
2. **Divide**: split the input into smaller parts, usually two halves
3. **Conquer**: call the same function on each part
4. **Combine**: build the final result from the results of the parts

In {ref}`ch-lab-06`, every recursive call removed one element from the input. D&C splits the input **in half**, and this changes the shape of the recursion.

### Simple recursion vs divide-and-conquer

With **simple recursion**, each call makes one recursive call on an input that is one element shorter:

```
Simple recursion:
    f([1,2,3,4,5,6,7,8])
    └─▶ f([2,3,4,5,6,7,8])
        └─▶ f([3,4,5,6,7,8])
            └─▶ f([4,5,6,7,8])
                └─▶ ... and so on

    → the calls form a chain: 8 elements = 8 calls waiting one inside the other
```

With **divide-and-conquer**, each call makes two recursive calls, one for each half:

```
Divide-and-conquer:
    f([1,2,3,4,5,6,7,8])         ← Level 1: full list
    │
    ├─▶ f([1,2,3,4])             ← Level 2: two halves
    │   ├─▶ f([1,2])             ← Level 3: quarters
    │   │   ├─▶ f([1])           ← Level 4: single elements
    │   │   └─▶ f([2])
    │   └─▶ f([3,4])
    │       ├─▶ f([3])
    │       └─▶ f([4])
    │
    └─▶ f([5,6,7,8])
        └─▶ ... the same shape as the left half

    → the calls form a tree: 8 elements = 4 levels
```

### Example: count the calls of divide-and-conquer

The diagram above shows the calls that a D&C function makes on a list of 8 elements. How many calls does a list of `n` elements need? The function that answers this question receives the length of the list, and it is itself an example of D&C. Let me build it one step at a time.

**Step 1: Base case**

Which list is not divided any further? A list of 1 element: it needs 1 call.

**Step 2: Divide**

A function that works on a list finds the position in the middle with `mid = len(items) // 2` and takes the two slices `items[:mid]` and `items[mid:]`. Here the input is the length `n`, and the divide step computes the lengths of the two halves: `n // 2` for the left one and `n - n // 2` for the right one. A list of 5 elements gives halves of 2 and 3 elements.

**Step 3: Conquer**

Assume the function already works on shorter lists, and call it on each half: `count_calls_dc(2)` returns `3`, and `count_calls_dc(3)` returns `5`.

**Step 4: Combine**

The list needs 1 call for itself, plus the calls of its two halves: `1 + 3 + 5 = 9`.

**Implementation:**

```{code-cell} python
def count_calls_dc(n):
    # Base case
    if n == 1:
        return 1

    # Divide
    left_length = n // 2
    right_length = n - left_length

    # Conquer
    left_calls = count_calls_dc(left_length)
    right_calls = count_calls_dc(right_length)

    # Combine
    return 1 + left_calls + right_calls

print(count_calls_dc(5))  # 9
print(count_calls_dc(8))  # 15
print(count_calls_dc(1))  # 1
```

**Execution trace for `count_calls_dc(5)`:**

```
count_calls_dc(5)
│
│   left = 2, right = 3
│
├─▶ count_calls_dc(2)
│   │
│   ├─▶ count_calls_dc(1) → 1  [base case]
│   ├─▶ count_calls_dc(1) → 1
│   │
│   └── returns 1 + 1 + 1 = 3
│
├─▶ count_calls_dc(3)
│   │
│   │   left = 1, right = 2
│   │
│   ├─▶ count_calls_dc(1) → 1
│   │
│   ├─▶ count_calls_dc(2)
│   │   │
│   │   ├─▶ count_calls_dc(1) → 1
│   │   ├─▶ count_calls_dc(1) → 1
│   │   │
│   │   └── returns 1 + 1 + 1 = 3
│   │
│   └── returns 1 + 1 + 3 = 5
│
└── returns 1 + 3 + 5 = 9
```

**Why is a list of one element the base case?**

With `n` equal to `1`, the left half has 0 elements and the right half has 1: the right half is the whole list again. A list of one element is the smallest input that the divide step cannot make smaller; therefore, the function must answer it directly.

**What changes with a long list?**

By default, Python allows at most 1000 levels of recursion and raises a `RecursionError` when a function goes beyond them. The `sum_list` of {ref}`ch-lab-06` hits this limit on a list of 1000 numbers, because its chain of calls is as long as the list. A D&C function hits the same limit only with a list so long that no computer has enough memory to store it.

```{admonition} Going deeper: how long can the list be?
:class: dropdown

**Each level doubles the length**

The first level of a D&C function works on the whole list, and each further level halves the parts until only single elements remain. Read from the bottom up, each level doubles the length that the function can handle:

- 1 level handles a list of 1 element
- 2 levels handle 2 elements
- 3 levels handle 4 elements
- 4 levels handle 8 elements

**How many elements for a given number of levels**

Starting from 1, the length doubles once for every level after the first; therefore, $k$ levels double it $k - 1$ times. For example, with 4 levels the length doubles 3 times, i.e. $1 \times 2 \times 2 \times 2 = 8$. A product of equal factors is written as a power, where the exponent counts the factors: $2 \times 2 \times 2 = 2^3$. In general, $k - 1$ doublings multiply 1 by 2 for $k - 1$ times; in conclusion, $k$ levels handle a list of

$$n = 2^{k-1}$$

elements.

**How many levels for a given number of elements**

If $k$ levels handle a list of $2^{k-1}$ elements, how many levels does a list of $n$ elements need? The answer depends on the exponent to which 2 must be raised to obtain $n$. This exponent is called the base-2 logarithm of $n$ and is written $\log_2 n$: $\log_2 8 = 3$, because $2^3 = 8$. Since $n = 2^{k-1}$, that exponent is $k - 1$; therefore,

$$k - 1 = \log_2 n \qquad \text{and} \qquad k = \log_2 n + 1$$

A list of 8 elements needs $\log_2 8 + 1 = 4$ levels.

**Lengths that are not powers of 2**

For a list of 5 elements, $\log_2 5$ is about 2.32. A function cannot have a fraction of a level, so the logarithm is rounded up: the list needs $3 + 1 = 4$ levels.

**The limit of Python**

By default, Python allows at most 1000 levels of recursion and raises a `RecursionError` when a function goes beyond them. The script that calls the function occupies one of these levels, which leaves 999 to the function. With $k = 999$, the rule $n = 2^{k-1}$ gives the length of the longest list:

$$n = 2^{998}$$

No computer has enough memory for a list of that length.
```

### Exercise 1.1: Find the longest word in a text

You are analyzing a literary text and want to find the longest word. Using divide-and-conquer, you can split the text, find the longest word in each half, and compare them.

This pattern is useful in text analysis: instead of scanning every word sequentially, D&C lets you process large texts by breaking them into manageable pieces.

```python
print(longest_word_dc("Entrò Carla; aveva indossato un vestitino di lanetta marrone"))
# Expected: "indossato" (9 letters, first among equals)

print(longest_word_dc("Als Gregor Samsa eines Morgens aus unruhigen Träumen erwachte, fand er sich in seinem Bett zu einem ungeheueren Ungeziefer verwandelt."))
# Expected: "ungeheueren" (11 letters)

print(longest_word_dc("Over many a quaint and curious volume of forgotten lore"))
# Expected: "forgotten" (9 letters)

print(longest_word_dc("Nevermore"))
# Expected: "Nevermore"

print(longest_word_dc(""))
# Expected: ""
```

````{admonition} Solution
:class: dropdown

```python
def longest_word_dc(text):
    words = text.split()

    # Base cases
    if len(words) == 0:
        return ""
    if len(words) == 1:
        return words[0]

    # Divide
    mid = len(words) // 2
    left_half = " ".join(words[:mid])
    right_half = " ".join(words[mid:])

    # Conquer
    longest_left = longest_word_dc(left_half)
    longest_right = longest_word_dc(right_half)

    # Combine: return the longer word
    if len(longest_left) >= len(longest_right):
        return longest_left
    else:
        return longest_right


print(longest_word_dc("Entrò Carla; aveva indossato un vestitino di lanetta marrone"))
# "indossato"

print(longest_word_dc("Als Gregor Samsa eines Morgens aus unruhigen Träumen erwachte, fand er sich in seinem Bett zu einem ungeheueren Ungeziefer verwandelt."))
# "ungeheueren"

print(longest_word_dc("Over many a quaint and curious volume of forgotten lore"))
# "forgotten"

print(longest_word_dc("Nevermore"))
# "Nevermore"

print(longest_word_dc(""))
# ""
```

**Execution trace for `longest_word_dc("Call me Ishmael")`:**

```
longest_word_dc("Call me Ishmael")
│
│   words = ["Call", "me", "Ishmael"]
│   mid = 1
│   left = "Call", right = "me Ishmael"
│
├─▶ longest_word_dc("Call")
│   └── returns "Call"  [base case: 1 word]
│
├─▶ longest_word_dc("me Ishmael")
│   │
│   │   words = ["me", "Ishmael"]
│   │   mid = 1
│   │   left = "me", right = "Ishmael"
│   │
│   ├─▶ longest_word_dc("me")
│   │   └── returns "me"
│   │
│   ├─▶ longest_word_dc("Ishmael")
│   │   └── returns "Ishmael"
│   │
│   │   len("me")=2 vs len("Ishmael")=7 → "Ishmael" wins
│   │
│   └── returns "Ishmael"
│
│   len("Call")=4 vs len("Ishmael")=7 → "Ishmael" wins
│
└── returns "Ishmael"
```

**Why the base case with 0 words?**

Every recursive call receives at least one word, and the base case with 1 word ends each branch. A list of 0 words appears only when the input text is empty or contains only spaces. Without this base case, `words` would be `[]` and `mid` would be `0`, which means both halves would be `""` again: the function would call itself on the same empty text until Python raises a `RecursionError`. It returns `""` because an empty text contains no word, yet the function must still return a string.

**Why `>=` and not `>`?**

The two operators give different results only when the two words have the same length. With `>=`, the left word wins a tie, and the function returns the first of the longest words; with `>`, the right word wins, and the function returns the last one. For example, `longest_word_dc("cat dog")` returns `"cat"` with `>=` and `"dog"` with `>`. Python's built-in `max()` follows the same convention as `>=`: among equal items, it returns the first one.
`````

---

### Exercise 1.2: Count character appearances in a text

You are analyzing a literary text and want to count how many times a specific character (like a letter or punctuation mark) appears. Use divide-and-conquer: split the text in half, count in each half, combine the results.

This mirrors how large-scale text analysis works: divide a massive corpus into chunks, process each chunk, aggregate results.

```python
text = "and his heart was going like mad and yes I said yes I will Yes."

print(count_char_dc(text, "y"))    # Expected: 2
print(count_char_dc(text, "s"))    # Expected: 6
print(count_char_dc(text, "."))    # Expected: 1
print(count_char_dc(text, "z"))    # Expected: 0
print(count_char_dc("", "a"))      # Expected: 0
print(count_char_dc("aaa", "a"))   # Expected: 3
```

`````{admonition} Solution
:class: dropdown

```python
def count_char_dc(text, char):
    # Base cases
    if len(text) == 0:
        return 0
    if len(text) == 1:
        if text == char:
            return 1
        else:
            return 0

    # Divide
    mid = len(text) // 2
    left_half = text[:mid]
    right_half = text[mid:]

    # Conquer and combine
    left_count = count_char_dc(left_half, char)
    right_count = count_char_dc(right_half, char)

    return left_count + right_count


text = "and his heart was going like mad and yes I said yes I will Yes."

print(count_char_dc(text, "y"))    # 2
print(count_char_dc(text, "s"))    # 6
print(count_char_dc(text, "."))    # 1
print(count_char_dc(text, "z"))    # 0
print(count_char_dc("", "a"))      # 0
print(count_char_dc("aaa", "a"))   # 3
```

**Execution trace for `count_char_dc("Romeo", "o")`:**

```
count_char_dc("Romeo", "o")
│
│   mid = 2
│   left = "Ro", right = "meo"
│
├─▶ count_char_dc("Ro", "o")
│   │
│   │   mid = 1
│   │   left = "R", right = "o"
│   │
│   ├─▶ count_char_dc("R", "o")
│   │   └── returns 0  [base case: "R" != "o"]
│   │
│   ├─▶ count_char_dc("o", "o")
│   │   └── returns 1  [base case: "o" == "o"]
│   │
│   └── returns 0 + 1 = 1
│
├─▶ count_char_dc("meo", "o")
│   │
│   │   mid = 1
│   │   left = "m", right = "eo"
│   │
│   ├─▶ count_char_dc("m", "o")
│   │   └── returns 0
│   │
│   ├─▶ count_char_dc("eo", "o")
│   │   │
│   │   ├─▶ count_char_dc("e", "o") → 0
│   │   ├─▶ count_char_dc("o", "o") → 1
│   │   │
│   │   └── returns 0 + 1 = 1
│   │
│   └── returns 0 + 1 = 1
│
└── returns 1 + 1 = 2
```

"Romeo" contains 2 occurrences of "o".
`````

---

## Part 2: Dynamic programming

In {ref}`ch-dynamic-programming`, you learned that **dynamic programming** (DP) is divide-and-conquer with a memory. In some problems the same sub-problem comes back many times, and solving it again each time is wasted work. DP stores every solution in a dictionary and reuses it when the sub-problem returns.

### Example: count the calls, with a memory

The `count_calls_dc` of Part 1 is one of those problems. Look at what it does for a list of 4 elements:

```
count_calls_dc(4)
│
├─▶ count_calls_dc(2)
│   │
│   ├─▶ count_calls_dc(1) → 1  [base case]
│   ├─▶ count_calls_dc(1) → 1  [base case]
│   │
│   └── returns 1 + 1 + 1 = 3
│
├─▶ count_calls_dc(2)            ← computed a second time
│   │
│   ├─▶ count_calls_dc(1) → 1
│   ├─▶ count_calls_dc(1) → 1
│   │
│   └── returns 1 + 1 + 1 = 3
│
└── returns 1 + 3 + 3 = 7
```

The two halves of a list of 4 elements have the same length, which means that the function asks itself the same question twice: how many calls for 2 elements? It works out the answer both times. The same happens at every level, and the waste grows with the length of the list: for a list of one million elements, `count_calls_dc` makes 1,999,999 calls.

The DP version receives a second parameter: a dictionary `d` that maps each length to its number of calls. Before computing anything, the function checks whether the dictionary already holds the answer.

```{code-cell} python
def count_calls_dp(n, d):
    if n not in d:                # Check: is the solution already stored?
        if n == 1:
            d[n] = 1              # Store the base case
        else:                     # Compute and store
            left_calls = count_calls_dp(n // 2, d)
            right_calls = count_calls_dp(n - n // 2, d)
            d[n] = 1 + left_calls + right_calls

    return d[n]

solutions = {}
print(count_calls_dp(8, solutions))  # 15
print(solutions)
print(count_calls_dp(1000000, {}))   # 1999999
```

**Execution trace for `count_calls_dp(8, {})`:**

```
count_calls_dp(8)
│
├─▶ count_calls_dp(4)
│   │
│   ├─▶ count_calls_dp(2)
│   │   │
│   │   ├─▶ count_calls_dp(1) → 1  [base case, stored]
│   │   ├─▶ count_calls_dp(1) → 1  [found in d]
│   │   │
│   │   └── stores and returns 1 + 1 + 1 = 3
│   │
│   ├─▶ count_calls_dp(2) → 3  [found in d]
│   │
│   └── stores and returns 1 + 3 + 3 = 7
│
├─▶ count_calls_dp(4) → 7  [found in d]
│
└── stores and returns 1 + 7 + 7 = 15
```

Each length is computed once; the second request for the same length finds its answer in the dictionary and returns at once. For a list of one million elements, `count_calls_dp` makes 65 calls in place of 1,999,999.

### A mental template

A DP function wraps the body of a recursive function in a check on the dictionary:

```
To solve PROBLEM(input, d):
1. If input is not a key of d:
   a. If input is the simplest case → store DIRECT_ANSWER in d[input]
   b. Otherwise → solve PROBLEM(smaller input, d) for each sub-problem,
      combine the results and store the combination in d[input]
2. Return d[input]
```

The dictionary travels through all the recursive calls as a parameter. Because it is mutable, a solution stored by one call is visible to every other call.

### Exercise 2.1: A sequence of numbers

A sequence starts with `0`, `1`, `1`. From there on, each number is the sum of the three numbers before it:

```
position:  0  1  2  3  4  5   6   7   8   9
number:    0  1  1  2  4  7  13  24  44  81
```

The number at position 5 is `7`, because `1 + 2 + 4 = 7`.

Implement the function `sequence(n, d)`, which returns the number at position `n`. The parameter `d` is the dictionary of the solutions already found.

```python
print(sequence(0, {}))   # Expected: 0
print(sequence(2, {}))   # Expected: 1
print(sequence(5, {}))   # Expected: 7
print(sequence(9, {}))   # Expected: 81
print(sequence(60, {}))  # Expected: 2544489349890656
```

`````{admonition} Solution
:class: dropdown

The first three positions are the base cases. Every other position needs the three positions before it, which are three sub-problems of the same kind.

```python
def sequence(n, d):
    if n not in d:
        if n == 0:
            d[n] = 0
        elif n <= 2:
            d[n] = 1
        else:
            d[n] = sequence(n - 1, d) + sequence(n - 2, d) + sequence(n - 3, d)

    return d[n]


print(sequence(0, {}))   # 0
print(sequence(2, {}))   # 1
print(sequence(5, {}))   # 7
print(sequence(9, {}))   # 81
print(sequence(60, {}))  # 2544489349890656
```

**Execution trace for `sequence(5, {})`:**

```
sequence(5)
│
├─▶ sequence(4)
│   │
│   ├─▶ sequence(3)
│   │   │
│   │   ├─▶ sequence(2) → 1  [base case, stored]
│   │   ├─▶ sequence(1) → 1  [base case, stored]
│   │   ├─▶ sequence(0) → 0  [base case, stored]
│   │   │
│   │   └── stores and returns 1 + 1 + 0 = 2
│   │
│   ├─▶ sequence(2) → 1  [found in d]
│   ├─▶ sequence(1) → 1  [found in d]
│   │
│   └── stores and returns 2 + 1 + 1 = 4
│
├─▶ sequence(3) → 2  [found in d]
│
├─▶ sequence(2) → 1  [found in d]
│
└── stores and returns 4 + 2 + 1 = 7
```
`````

---

### Exercise 2.2: Find the bugs

Each of the following functions uses dynamic programming and has a bug. Find what is wrong in each function and fix it.

**Bug 1:**

The function `power_of_two(n, d)` returns 2 raised to `n`. It splits the exponent in two halves, because multiplying 2 by itself `n` times gives the same result as multiplying the two halves of that product: $2^{10}$ is $2^5$ times $2^5$.

```python
def power_of_two(n, d):
    if n not in d:
        if n == 0:
            return 1
        elif n == 1:
            return 2
        else:
            return power_of_two(n // 2, d) * power_of_two(n - n // 2, d)

    return d[n]
```

`````{admonition} Solution
:class: dropdown

**The solutions are not stored**

The function checks the dictionary but does not store anything in it: every branch returns its result directly. The dictionary is empty at every call, the check `n not in d` is true each time, and the function computes each power again whenever it is requested. Each branch must store its result in `d[n]`, and the function must end with a single `return d[n]`.

```python
# Fixed version
def power_of_two(n, d):
    if n not in d:
        if n == 0:
            d[n] = 1              # Fixed: store the result
        elif n == 1:
            d[n] = 2              # Fixed: store the result
        else:                     # Fixed: store the result
            d[n] = power_of_two(n // 2, d) * power_of_two(n - n // 2, d)

    return d[n]

solutions = {}
print(power_of_two(10, solutions))  # 1024
print(solutions)                    # {1: 2, 2: 4, 3: 8, 5: 32, 10: 1024}
```
`````

**Bug 2:**

The function `count_ancestors(generations, d)` returns the number of your ancestors in a given number of generations. Going back 1 generation you find 2 ancestors, your parents; going back 2 generations you find 6, your parents and your 4 grandparents. Each parent counts as 1 ancestor and adds the ancestors of their own side of the family, which cover one generation fewer.

```python
def count_ancestors(generations, d):
    if generations not in d:
        if generations == 0:
            d[generations] = 0
        else:
            mother_side = 1 + count_ancestors(generations - 1, {})
            father_side = 1 + count_ancestors(generations - 1, {})
            d[generations] = mother_side + father_side

    return d[generations]
```

`````{admonition} Solution
:class: dropdown

**Every recursive call receives a new dictionary**

The recursive calls receive `{}`, a new empty dictionary, in place of `d`. Each call stores its solution in a dictionary that no other call can see, which means that no stored solution is found again: the function counts the ancestors of the mother's side and then repeats the whole count for the father's side. At the end, the dictionary passed to the first call contains the last result only. The recursive calls must receive the same dictionary `d`.

```python
# Fixed version
def count_ancestors(generations, d):
    if generations not in d:
        if generations == 0:
            d[generations] = 0
        else:
            mother_side = 1 + count_ancestors(generations - 1, d)   # Fixed: d
            father_side = 1 + count_ancestors(generations - 1, d)   # Fixed: d
            d[generations] = mother_side + father_side

    return d[generations]

solutions = {}
print(count_ancestors(3, solutions))  # 14
print(solutions)                      # {0: 0, 1: 2, 2: 6, 3: 14}
```
`````

**Bug 3:**

The function `double_sequence(n, d)` returns the number at position `n` of a sequence that starts with `0`, `1`. From there on, each number is twice the number before it, plus the number two positions before: `0, 1, 2, 5, 12, 29, 70`.

```python
def double_sequence(n, d):
    if n not in d:
        if n == 0:
            d[n] = 0
        elif n == 1:
            d[n] = 1
        else:
            d[n - 1] = 2 * double_sequence(n - 1, d) + double_sequence(n - 2, d)

    return d[n]
```

`````{admonition} Solution
:class: dropdown

**The solution is stored under the wrong key**

The recursive step stores its result in `d[n - 1]` when it should use `d[n]`. The call `double_sequence(2, d)` computes `2`, writes it under the key `1` over the correct value stored there, and then looks for the key `2`, which does not exist: Python raises a `KeyError`. The key must be the input of the call.

```python
# Fixed version
def double_sequence(n, d):
    if n not in d:
        if n == 0:
            d[n] = 0
        elif n == 1:
            d[n] = 1
        else:                     # Fixed: d[n]
            d[n] = 2 * double_sequence(n - 1, d) + double_sequence(n - 2, d)

    return d[n]

print(double_sequence(5, {}))  # 29
```
`````

---

## Part 3: Recursion on trees

In {ref}`ch-trees`, you created trees with the `anytree` library. Add it to your project:

```bash
uv add anytree
```

A tree fits recursion well, because every node is the root of a smaller tree made of its descendants. The divide step is already in the data: the sub-problems of a node are its children.

The examples of this part use a small tree that describes the structure of a book:

```python
from anytree import Node

book = Node("book")
chapter_1 = Node("chapter 1", book)
chapter_2 = Node("chapter 2", book)
paragraph_1 = Node("paragraph 1", chapter_1)
paragraph_2 = Node("paragraph 2", chapter_1)
paragraph_3 = Node("paragraph 3", chapter_2)
text_1 = Node("Alice was beginning to get very tired", paragraph_1)
quotation_1 = Node("quotation", paragraph_1)
text_2 = Node("and what is the use of a book", quotation_1)
text_3 = Node("So she was considering in her own mind", paragraph_2)
text_4 = Node("There was nothing so very remarkable in that", paragraph_3)
```

```
book
├── chapter 1
│   ├── paragraph 1
│   │   ├── Alice was beginning to get very tired
│   │   └── quotation
│   │       └── and what is the use of a book
│   └── paragraph 2
│       └── So she was considering in her own mind
└── chapter 2
    └── paragraph 3
        └── There was nothing so very remarkable in that
```

### Example: count the nodes of a tree

How many nodes does the tree that starts at a given node contain? The node itself counts as one; each child then adds the nodes of its own tree.

```python
def count_nodes(node):
    total = 1

    for child in node.children:              # Divide: one sub-problem per child
        total = total + count_nodes(child)   # Conquer and combine

    return total


print(count_nodes(book))       # 11
print(count_nodes(chapter_1))  # 7
print(count_nodes(text_4))     # 1
```

The function has no `if` for the base case, yet it stops. A node without children is a leaf: its `children` tuple is empty, the loop does not run, and the function returns `1` with no recursive call.

You can check the result with a variable that `anytree` provides: `len(book.descendants) + 1` is `11` as well.

### Exercise 3.1: Count the levels of a tree

The root of a tree is at level 1, its children are at level 2, their children at level 3. Implement the function `count_levels(node)`, which returns the number of levels of the tree that starts at `node`.

```python
print(count_levels(book))       # Expected: 5
print(count_levels(chapter_2))  # Expected: 3
print(count_levels(text_1))     # Expected: 1
```

`````{admonition} Solution
:class: dropdown

A node adds one level to the deepest of the trees that start at its children. The loop looks for that deepest tree; for a leaf it does not run, `deepest` is still `0`, and the function returns `1`.

```python
def count_levels(node):
    deepest = 0

    for child in node.children:          # Divide: one sub-problem per child
        levels = count_levels(child)     # Conquer
        if levels > deepest:             # Combine: keep the most levels found so far
            deepest = levels

    return 1 + deepest


print(count_levels(book))       # 5
print(count_levels(chapter_2))  # 3
print(count_levels(text_1))     # 1
```

**Execution trace for `count_levels(chapter_1)`:**

```
count_levels(chapter 1)
│
├─▶ count_levels(paragraph 1)
│   │
│   ├─▶ count_levels(Alice was...) → 1         [leaf]
│   │   1 > 0? yes → deepest = 1
│   │
│   ├─▶ count_levels(quotation)
│   │   │
│   │   ├─▶ count_levels(and what is...) → 1   [leaf]
│   │   │   1 > 0? yes → deepest = 1
│   │   │
│   │   └── returns 1 + 1 = 2
│   │
│   │   2 > 1? yes → deepest = 2
│   │
│   └── returns 1 + 2 = 3
│
│   3 > 0? yes → deepest = 3
│
├─▶ count_levels(paragraph 2)
│   │
│   ├─▶ count_levels(So she was...) → 1        [leaf]
│   │   1 > 0? yes → deepest = 1
│   │
│   └── returns 1 + 1 = 2
│
│   2 > 3? no → deepest = 3
│
└── returns 1 + 3 = 4
```
`````
