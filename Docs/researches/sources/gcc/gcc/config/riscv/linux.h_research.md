# Research: sources/gcc/gcc/config/riscv/linux.h

## Purpose
Defines GCC driver/linker specs for RISC-V GNU/Linux targets, including glibc and musl dynamic loader naming.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()`.
- `GLIBC_DYNAMIC_LINKER`, `MUSL_ABI_SUFFIX`, `MUSL_DYNAMIC_LINKER`, and `ICACHE_FLUSH_FUNC`.
- `CPP_SPEC`, `LD_EMUL_SUFFIX`, `LINK_SPEC`, `STARTFILE_PREFIX_SPEC`, and `RISCV_USE_CUSTOMISED_MULTI_LIB`.

## Control flow
This file participates only through GCC spec expansion. The driver uses the strings to select ABI-specific ELF emulation, endianness, pthread preprocessing, and runtime linker paths for shared, static, and static-pie links.

## Dependencies
Depends on the generic GNU user-space infrastructure and on variables/macros supplied elsewhere in the RISC-V target configuration.

## Integration points
Used by Linux-targeted RISC-V compiler builds and paired with multilib-selection logic keyed by ABI.

## Risks
The musl suffix logic is encoded directly in spec strings, so ABI mapping bugs are easy to encode and hard to notice until link or runtime. It also mirrors logic found in related OS headers, creating maintenance duplication.

## Test/build signals
Confidence comes from Linux target-driver regression coverage, especially dynamic linker path checks and ABI/multilib combinations. The header itself has no executable validation.
