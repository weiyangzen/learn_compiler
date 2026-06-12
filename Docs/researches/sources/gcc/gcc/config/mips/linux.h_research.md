# Research: sources/gcc/gcc/config/mips/linux.h

## Purpose
This header defines MIPS Linux-family dynamic-linker and executable-stack policy details, especially for different ABIs, libcs, endianness, NaN encodings, and soft-float combinations.

## Important APIs/Data Structures
- Linker emulation macros: `GNU_USER_LINK_EMULATION32`, `GNU_USER_LINK_EMULATION64`, `GNU_USER_LINK_EMULATIONN32`.
- Dynamic linker strings for glibc, uClibc, musl, and bionic across 32-bit, 64-bit, and n32 variants.
- `GNU_USER_DYNAMIC_LINKERN32` chooses the active n32 linker with `CHOOSE_DYNAMIC_LINKER`.
- `NEED_INDICATE_EXEC_STACK` is derived from `TARGET_LIBC_GNUSTACK` or `TARGET_SOFT_FLOAT`.

## Control Flow
This file is declarative. The driver/linker specs use the string macros to select the correct dynamic loader path based on ABI, endian, NaN-2008 mode, ISA revision, and soft-float options.

## Dependencies
- Depends on libc-selection infrastructure such as `CHOOSE_DYNAMIC_LINKER`.
- Consumed by higher-level spec headers like `gnu-user.h` and `linux-common.h`.

## Integration Points
- Integrates with final link-line construction for Linux-family MIPS targets.
- Influences executable-stack marking policy.

## Risks
- Loader path strings are user-visible runtime ABI contracts. Incorrect paths cause binaries to fail at startup rather than at compile time.
- The conditional expansions cover many combinations, so rarely-tested branches can drift.

## Test/Build Signals
Important signals are link-spec tests for each ABI/libc combination and runtime smoke tests confirming binaries reference the expected interpreter paths.
