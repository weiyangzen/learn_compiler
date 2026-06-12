# Research: sources/gcc/gcc/config/riscv/elf.h

## Purpose
Supplies GCC driver/linker specs for bare-metal `riscv*-elf` targets, assuming a Newlib-style runtime environment.

## Important APIs/data structures
- `LINK_SPEC` for ELF emulation selection, endianness, and relax handling.
- `LIB_SPEC` with grouped `-lc` and `-lgloss` plus a multilib sanity hook.
- `STARTFILE_SPEC`, `ENDFILE_SPEC`, and `RISCV_USE_CUSTOMISED_MULTI_LIB`.

## Control flow
This file contributes declarative driver specs. GCC expands the strings during final link command construction to choose emulation mode, runtime libraries, and startup/end files.

## Dependencies
Depends on upstream spec variables like `XLEN_SPEC`, `DEFAULT_ENDIAN_SPEC`, and `%:riscv_multi_lib_check()`. Assumes Newlib/libgloss conventions rather than glibc or musl.

## Integration points
Selected by RISC-V target configuration for bare-metal builds and paired with multilib selection logic elsewhere in the port.

## Risks
Spec strings are hard to reason about and easy to break with small edits. Library ordering is significant because the file explicitly handles `libc`/`libgloss` circular dependence.

## Test/build signals
Failures show up at link time: wrong emulation, missing startup objects, or bad multilib selection. There is no local test logic in the header.
