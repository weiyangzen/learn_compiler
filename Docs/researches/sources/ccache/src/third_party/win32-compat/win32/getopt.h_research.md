# Research: sources/ccache/src/third_party/win32-compat/win32/getopt.h

## Purpose
This header declares the Windows getopt compatibility API and selects ANSI or Unicode entry points based on `_UNICODE`.

## Important APIs/Data Structures
- Import/export macro `_GETOPT_API` switches among static, DLL export, and DLL import modes based on `STATIC_GETOPT` and `EXPORTS_GETOPT`.
- GNU-compatible constants are defined: `no_argument`, `required_argument`, `optional_argument`, plus shorter aliases like `ARG_REQ`.
- `struct option_a` and `struct option_w` describe long-option tables for ANSI and wide builds.
- Exported globals include `optind`, `opterr`, `optopt`, `optarg_a`, and `optarg_w`.
- Declared APIs include `getopt_a`, `getopt_long_a`, `getopt_long_only_a`, and wide-character counterparts, with macro aliases mapping `getopt`, `getopt_long`, `option`, and `optarg` to the selected character width.

## Control Flow
The header first validates mutually exclusive build definitions, then establishes C versus C++ linkage helpers and symbol visibility macros. It defines the option constants and structures, declares both ANSI and Unicode parser entry points, and finally aliases the generic names to either the narrow or wide implementation according to `_UNICODE`.

## Dependencies
The header depends on standard `<string.h>` and `<wchar.h>`. Its behavior is tightly coupled to the implementation in `getopt.c` and the CMake-provided `STATIC_GETOPT` definition.

## Integration Points
Any Windows/MSVC code that wants POSIX-like option parsing includes this header. Linking through `win32_compat` satisfies the declarations. The generic macro aliases let upstream code call `getopt` without manually choosing `char` versus `wchar_t` functions.

## Risks
The import/export logic is build-sensitive and will fail if `STATIC_GETOPT` and `EXPORTS_GETOPT` are both set. Macro aliasing can obscure which ABI is actually in use, especially in mixed narrow/wide code. The header also emits `#pragma message` diagnostics for DLL import/export modes, which can add build noise.

## Test/Build Signals
The primary signal is compile/link success of Windows targets using these declarations. The absence of dedicated tests in the listed files means behavior is probably covered indirectly by Windows command-line paths rather than by unit-level validation here.
