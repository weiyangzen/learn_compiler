# Research: sources/gcc/libbacktrace/testlib.h

## Purpose
Declares the shared types, globals, portability macros, and helper functions used by libbacktrace test programs.

## Important APIs and Data Structures
- Compatibility macros for `__attribute__` and `ATTRIBUTE_UNUSED`.
- `struct info`, `struct bdata`, `struct sdata`, and `struct symdata` model captured backtrace, simple-PC, and symbol-info results.
- Extern declarations expose shared globals `state` and `failures` plus all callbacks defined in `testlib.c`.

## Control Flow
This header has no executable control flow, but it shapes the test harness by standardizing callback signatures and storage layouts across the various test binaries.

## Dependencies
Depends on `size_t`, `uintptr_t`, and the libbacktrace callback ABI being visible through inclusion order in the tests.

## Integration Points
Included by almost every test file in the selected libbacktrace set. It is the contract that lets different tests reuse the same callback implementations without duplicating structs or function declarations.

## Risks
The header assumes GCC-style attributes are available or harmlessly ignorable. Inclusion order mistakes could surface if consumers do not already have integer typedefs visible.

## Test/Build Signals
Build success for the surrounding tests confirms that the declarations here match the implementations in `testlib.c` and the public libbacktrace headers.
