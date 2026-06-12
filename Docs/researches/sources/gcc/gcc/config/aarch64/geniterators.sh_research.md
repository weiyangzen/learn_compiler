# Research: sources/gcc/gcc/config/aarch64/geniterators.sh

## Purpose
Generates `aarch64-builtin-iterators.h` from `iterators.md` by converting GCC mode-iterator definitions into `BUILTIN_<ITERATOR>` macros for builtin-description code.

## Important APIs/Data Structures
The main logic is an embedded AWK script that tracks whether it is inside a `define_mode_iterator`, accumulates multiline definitions in `s`, strips conditions/comments, splits the resulting mode list, and prints `VAR<N>`-style macro wrappers.

## Control Flow
The AWK script emits a generated-header prologue in `BEGIN`, strips comments from each input line, accumulates iterator definitions until parenthesis counts show the form is complete, normalizes whitespace and removes conditions, and finally prints one `#define BUILTIN_*` macro per accepted iterator.

## Dependencies
Depends on POSIX shell, AWK, and the syntax shape of `iterators.md` mode-iterator forms. It also assumes downstream code understands the generated `VAR<N>(T, N, MAP, FLAG, ...)` convention.

## Integration Points
This is a generator step in the AArch64 builtin pipeline. The generated header feeds GCC source that needs iterator-to-mode expansion for builtin declarations or lowering tables.

## Risks
The parser is intentionally lightweight and syntax-driven, so unusual formatting or new iterator forms could be skipped silently. Because it strips conditions, generator/backend expectations must stay aligned.

## Test/Build Signals
The primary signal is deterministic generation of `aarch64-builtin-iterators.h` and successful compilation of code that includes it. Breakage normally appears during generator runs or builtin-table compilation.
