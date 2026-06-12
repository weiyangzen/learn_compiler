# Research: sources/bison/data/skeletons/c-like.m4

## Purpose
`c-like.m4` provides the minimal shared macro layer for C-family skeletons. Its job is to standardize comment emission and the expansion of semantic-value and location references used inside user actions.

## Important APIs/Data Structures
- `_b4_comment` and `b4_comment`: render comment blocks while escaping embedded comment delimiters and preserving indentation.
- `_b4_dollar_dollar`: computes the correct value-field expression for `$$`-style semantic access.
- `b4_dollar_pushdef` and `b4_dollar_popdef`: temporarily bind `b4_dollar_dollar` and `b4_at_dollar` for a specific semantic-value pointer and location object.

## Control Flow
- The file defines comment rendering first because many later skeleton diagnostics and generated comments depend on it.
- It then defines a small semantic-access stack discipline: push action-local bindings before expanding user code, and pop them afterward.
- There is no top-level generation path; all behavior is activated when other skeletons invoke these macros.

## Dependencies
- `b4_gsub` and `b4_symbol_value` from the wider Bison M4 environment.
- Consumer skeletons such as `c.m4`, `c++.m4`, and `d.m4` that decide what concrete semantic-value and location expressions should be bound.

## Integration Points
- Comment formatting here shapes generated comments in both C and C++ outputs.
- The `b4_dollar_*` helpers are the bridge between generic user-action text and language-specific lvalue expressions for semantic values and locations.

## Risks
- Misbinding `b4_dollar_dollar` or `b4_at_dollar` would corrupt user-action expansion across multiple languages.
- Comment escaping has to prevent accidental terminator injection; mistakes would generate invalid source.

## Test/Build Signals
- Any parser action, destructor, or printer expansion in C-like languages exercises these helpers.
- Tests involving user comments, `%printer`, `%destructor`, `$$`, and `@$` are the most direct coverage.
