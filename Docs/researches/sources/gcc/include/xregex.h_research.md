# Research: sources/gcc/include/xregex.h

## Purpose
This header creates a namespaced copy of the regex API by renaming public symbols before including the actual regex declarations. Its role is collision avoidance.

## Important APIs/Data Structures
There are no new runtime structures here. Instead, the header remaps names such as `regcomp`, `regexec`, `regfree`, `re_search`, `re_match`, `re_compile_pattern`, `re_set_syntax`, `re_syntax_options`, `re_comp`, and `re_exec` to `xreg*`/`xre_*` forms. It then includes `xregex2.h`, which provides the full declaration set under those remapped names.

## Control Flow
All work happens in preprocessing. By defining the rename macros first, every declaration inside `xregex2.h` is emitted with the `x`-prefixed external symbol names instead of the libc names.

## Dependencies
Its sole direct dependency is `xregex2.h`. Semantically, it also depends on consumers including this wrapper instead of including the raw regex header when symbol isolation is required.

## Integration Points
This header integrates GCC/libiberty regex support into environments where the process may already link against another regex implementation or libc-exported regex symbols. It avoids external namespace clashes without changing the underlying API shape.

## Risks
Including the wrong header order can defeat the renaming strategy. Because the header only renames names and does not alter semantics, ABI mismatches still remain possible if object files disagree on whether the prefixed or unprefixed declarations were used.

## Test/Build Signals
The build signal is the full list of `#define` renames plus `_REGEX_RE_COMP`. Verification is mainly link-level: objects using this wrapper should resolve `xreg*`/`xre_*` symbols rather than the system regex names.
