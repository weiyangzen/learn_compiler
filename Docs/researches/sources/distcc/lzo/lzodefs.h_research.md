# Research: sources/distcc/lzo/lzodefs.h

## Purpose
Supplies LZO’s low-level portability and compiler-detection machinery. It maps compilers, language modes, architectures, endianness, ABI models, integer widths, calling conventions, warning controls, and compile-time assertion helpers into a consistent macro environment used by `lzoconf.h` and the rest of the library.

## Important APIs/Data Structures
- Language and compiler detection macros such as `LZO_LANG_C`, `LZO_LANG_CXX`, and `LZO_LANG_ASSEMBLER`.
- Warning and CRT compatibility macros for multiple compilers, including `_CRT_*` settings and `-Wundef` suppression paths.
- Integer constant helpers `LZO_0xffffUL` and `LZO_0xffffffffUL`.
- Broken-toolchain and legacy-environment markers such as `LZO_BROKEN_*` and `__LZO_RENAME_*`.
- Compile-time assertion support via `LZO_COMPILE_TIME_ASSERT_HEADER(...)`.
- ABI and endianness classification macros such as `LZO_ABI_BIG_ENDIAN`, `LZO_ABI_LITTLE_ENDIAN`, `LZO_ABI_LLP64`, and related `LZO_TYPEOF_*` families.

## Control Flow
The header is almost entirely preprocessor control flow. It conditionally normalizes platform macros, disables problematic warnings, identifies the active language mode, derives integer-size and ABI properties, and defines assertion machinery. Later stages compute endianness, word size, preferred exact-width types, and pointer/integer compatibility so that `lzoconf.h` can safely expose public types.

## Dependencies
Relies heavily on compiler predefined macros, `<limits.h>` values, and standard integer and pointer semantics.
- Is consumed by `lzoconf.h`, which expects these portability decisions to be settled before public API types are declared.

## Integration Points
This file is the portability substrate for the embedded LZO library, and therefore indirectly for distcc’s compression support.
- Any distcc source that includes `lzoconf.h` inherits the compiler, ABI, and warning policy decisions made here.

## Risks
This header is dense, global, and preprocessor-heavy, so small edits can have large cross-platform effects.
- It intentionally contains branches for old and obscure compilers, which increases maintenance cost and makes reasoning from one host platform alone unsafe.
- Many invariants are enforced through macro logic rather than executable tests, so failures often surface only on less common architectures or toolchains.

## Test/Build Signals
Its main signal is build portability: if this header works, the bundled LZO library has a coherent view of the current compiler and ABI.
- The large number of compile-time assertions and architecture branches indicate it is exercised primarily through successful compilation across environments rather than through runtime unit tests.
