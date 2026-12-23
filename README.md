# Grammar Analyzer

A web tool that classifies a phrase-structure grammar by the Chomsky hierarchy and lists strings it can generate. Built for CSC510 (Q3: Language and Grammar).

**Live demo:** https://tepungpelita1.github.io/CSC510-Q3-Grammar/

## Features

- Classifies a grammar as Type 0, 1, 2 or 3
- Generates up to 20 strings, shortest first
- Includes an input guide and a short Chomsky hierarchy reference on the page

## Input format

| Field | Meaning | Example |
|---|---|---|
| Vocabulary (V) | All symbols, comma-separated | `S, A, B, a, b` |
| Terminals (T) | Symbols that appear in the final strings | `a, b` |
| Start symbol (S) | Where every derivation begins | `S` |
| Productions (P) | Rules, separated by commas or new lines | `S -> AB, A -> ab, B -> bb` |

Use `->` for a rule, `|` for alternatives and `e` for epsilon (ε). Each symbol must be a single character.

## Examples

| Productions | Result | Shortest strings |
|---|---|---|
| `S -> aS \| b` | Type 3: Regular | `b`, `ab`, `aab` |
| `S -> AB, A -> ab, B -> bb` | Type 2: Context-Free | `abbb` |
| `S -> aSb \| ab` | Type 2: Context-Free | `ab`, `aabb`, `aaabbb` |

## Run locally

There is nothing to install or build. Clone the repository and open `index.html` in a browser.

## Limits

String generation stops at 20 strings, 15 derivation steps or 30 characters, so the list is a sample and not the full language.
