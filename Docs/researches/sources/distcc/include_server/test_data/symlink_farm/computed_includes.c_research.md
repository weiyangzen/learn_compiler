# Research: sources/distcc/include_server/test_data/symlink_farm/computed_includes.c

## Purpose
Replicates the computed-include stress fixture inside a symlink farm. It checks whether the include server handles macro-expanded include names correctly when both the translation unit and many supporting paths are symbolic links.

## Important APIs/Data Structures
- Object-like macro `A` expands to `"p1.h"`.
- Function-like macro `m(a)` pastes `a` with either `_pre.c` or `_post.c` and wraps the result in angle brackets.
- Conditional branch on `#ifdef C` chooses the pre or post include target.

## Control Flow
The preprocessor first expands `A` and includes `p1.h`. It then selects one of two `m(abc)` definitions based on `C`, token-pastes the suffix, and includes either `<abc_pre.c>` or `<abc_post.c>`.

## Dependencies
Depends on symlinked `p1.h`, `abc_pre.c`, and `abc_post.c` in the same directory.
- Also depends on preprocessor support for macro substitution inside `#include`.

## Integration Points
This is the symlink-topology counterpart of `test_data/computed_includes.c`.
- It integrates with include-server path-canonicalization logic, macro expansion logic, and fixture setup for linked directory trees.

## Risks
Computed includes are harder than literal includes because resolution happens after macro expansion and token pasting.
- Symlink traversal can expose bugs where caches key on raw path strings instead of canonical paths, producing duplicate or missed nodes.

## Test/Build Signals
Clearly a parser/preprocessor fixture rather than normal application code.
- The combination of macro-pasted include names and symlinked inputs makes it a targeted regression signal for include-server correctness.
