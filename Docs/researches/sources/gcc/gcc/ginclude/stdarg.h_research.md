# Research: sources/gcc/gcc/ginclude/stdarg.h

## Purpose
This is GCC's `<stdarg.h>` implementation. It defines the portable variadic argument interface on top of compiler builtins while preserving many historical system-header guard conventions so GCC's header can coexist with platform libc headers.

## Important APIs/Data Structures
- `__gnuc_va_list` typedef to `__builtin_va_list`.
- User-facing macros: `va_start`, `va_end`, `va_arg`, `va_copy`, `__va_copy`.
- Conditional `va_list` typedef exposure, with extensive compatibility guards for SVR4, BSD, SCO, Windows NT, BeOS, and other legacy environments.
- C23/C++26 version macro `__STDC_VERSION_STDARG_H__`.

## Control Flow
The file's "control flow" is preprocessor-heavy. It distinguishes internal requests such as `__need___va_list`, installs `__gnuc_va_list`, optionally installs `va_list` depending on the including context, and switches `va_start` from `__builtin_va_start` to `__builtin_c23_va_start` in newer language modes.

## Dependencies
It depends on compiler builtins for variadic support and on many platform-specific predefined macros to avoid clashing with system header conventions. It does not need additional includes.

## Integration Points
This header is part of GCC's runtime header set and is consumed by user code and other standard headers. Its special-case behavior for not defining `va_list` when included from `stdio.h` is a direct integration point with the surrounding libc header ecosystem.

## Risks
The compatibility surface is broad and fragile. Small changes to guard macros can create duplicate typedefs or missing `va_list` definitions on specific platforms. The standard-mode-sensitive `va_start` definition also means behavior changes with `-std=` selection.

## Test/Build Signals
The relevant signals are preprocessing and compile tests across C89 through C23, C++, and multiple libc/platform combinations. This file is especially sensitive to header-order tests and duplicate-definition regressions.
