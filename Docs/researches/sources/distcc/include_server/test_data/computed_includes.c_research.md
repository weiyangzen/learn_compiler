# Research: sources/distcc/include_server/test_data/computed_includes.c

## Purpose
Exercises macro-expanded include operands, conditional macro definitions, and token pasting in include names.

## Important APIs/Data Structures
- `#define A "p1.h"` followed by `#include A`.
- Conditional macro `m(a)` that expands to either `<a##_pre.c>` or `<a##_post.c>`.
- Token pasting via `##` inside an include-producing macro.

## Control Flow
The file first includes `p1.h` through a simple object-like macro, then conditionally defines `m(a)` based on `C`, and finally includes `m(abc)`, which should resolve to either `abc_pre.c` or `abc_post.c`.

## Dependencies
Depends on `p1.h`, `abc_pre.c`, and `abc_post.c` being discoverable and on a parser that models macro substitution for include directives.

## Integration Points
This is a focused parser fixture for the include server’s computed-include resolution logic.

## Risks
Implementations that only scan literal `#include "..."` or `#include <...>` forms will miss both includes. Token-paste handling is especially easy to under-implement.

## Test/Build Signals
The file is compact but high-signal: successful analysis should record dependencies on `p1.h` and one of the `abc_*.c` companions.
