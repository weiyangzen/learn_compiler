# Research: sources/gcc/gcc/algol68/a68-parser-keywords.cc

## Purpose
This file builds and queries the token and keyword tables used by the Algol 68 front end. It centralizes keyword spelling, stropping-aware lookup, token interning, and initialization of the parser’s reserved-word tree, including GNU and module-related extensions when enabled.

## Important APIs/data structures
- `a68_strop_keyword(const char *keyword)` returns the written form of a canonical uppercase keyword under the active stropping regime.
- `a68_add_token(TOKEN_T **p, const char *t)` interns token text into a binary tree and returns the canonical `TOKEN_T`.
- `a68_find_keyword(KEYWORD_T *p, const char *t)` looks up keyword text, optionally case-insensitively under supper stropping.
- `a68_find_keyword_from_attribute(KEYWORD_T *p, enum a68_attribute a)` searches the keyword tree by parser attribute.
- `a68_set_up_tables(void)` populates the global keyword tree `A68(top_keyword)`.
- The file uses binary-tree nodes `TOKEN_T` and `KEYWORD_T`, with `LESS/MORE` links and per-node `TEXT` and `ATTRIBUTE`.

## Control flow
- `a68_strop_keyword` copies the input spelling onto stack storage, lowercases it when supper stropping is active, and duplicates the result into GC-managed memory.
- `a68_add_token` performs standard BST insertion by `strcmp`, returning the existing node on equality so token text is interned.
- `a68_find_keyword` mirrors that BST walk, but switches to `strcasecmp` when the current stropping regime makes keywords case-insensitive.
- `a68_find_keyword_from_attribute` recursively scans the keyword tree because it is keyed by text, not attribute.
- `a68_set_up_tables` inserts keywords in a deliberately randomized-looking order to keep the unbalanced BST reasonably shaped. It conditionally adds GNU-extension symbols, module/report language symbols, and comment/pragmat spellings depending on `OPTION_STRICT` and the current stropping regime, then installs the main language token set.

## Dependencies
- Includes `a68.h`.
- Depends on global options in `A68_JOB`, especially `OPTION_STROPPING` and `OPTION_STRICT`.
- Uses GCC GC allocation helpers `ggc_cleared_alloc` and `ggc_strdup`.

## Integration points
- Scanner/tokenizer code depends on these tables to classify token spellings as keywords versus identifiers/operators.
- Parser diagnostics and mode formatting reuse `a68_strop_keyword` so emitted keywords match the user’s chosen stropping regime.
- Extraction and token surgery code in `a68-parser-extract.cc` relies on token interning via `a68_add_token`.

## Risks
- The keyword and token tables are plain binary trees, so insertion order matters for lookup cost; the manual “randomized” setup order is a maintenance-sensitive optimization.
- `a68_strop_keyword` allocates a GC string on every call, which is fine for compiler-lifetime allocations but can increase memory use under heavy diagnostic/debug printing.
- Conditional keyword availability means parser behavior changes with strictness and stropping settings; new keywords must be added carefully to avoid namespace collisions.

## Test/build signals
- Build signal is successful compilation with GC allocation templates and option macros available.
- Runtime signals are correct token classification, proper case sensitivity under supper stropping, and correct presence/absence of extension keywords under strict mode.
- Good regression tests would cover keyword lookup in multiple stropping modes, duplicate token interning, and extension keyword gating.
