# Research: sources/gcc/gcc/config/aarch64/aarch64-netbsd.h

## Purpose
This header specializes the AArch64 target for NetBSD, defining linker emulation choices, driver specs, preprocessor hooks, and errata-spec integration for that OS.

## Important APIs/data structures
- Key macros include `TARGET_LINKER_BIG_EMULATION`, `TARGET_LINKER_LITTLE_EMULATION`, `TARGET_LINKER_EMULATION`, `SUBTARGET_EXTRA_LINK_SPEC`, `NETBSD_ENTRY_POINT`, `NETBSD_TARGET_LINK_SPEC`, `CC1_SPEC`, `CC1PLUS_SPEC`, `LINK_SPEC`, `TARGET_OS_CPP_BUILTINS`, `SUBTARGET_CPP_SPEC`, and `EXTRA_SPECS`.
- Endianness selects the default linker emulation through `TARGET_BIG_ENDIAN_DEFAULT`.

## Control flow
- Like other target headers, behavior is declarative through macros.
- GCC’s driver and backend use these definitions to select the right linker emulation, preprocessor builtins, and extra specs for NetBSD ELF targets.
- The header falls back to `AARCH64_ERRATA_COMPILE_SPEC` for cc1 and cc1plus if those specs were not already defined.

## Dependencies
- Assumes the NetBSD target environment provides macros such as `NETBSD_LINK_SPEC_ELF`, `NETBSD_OS_CPP_BUILTINS_ELF`, `NETBSD_CPP_SPEC`, and `NETBSD_SUBTARGET_EXTRA_SPECS`.
- Integrates with generic AArch64 errata link/compile specs and asm CPU specs.

## Integration points
- Included as the OS-specific layer for NetBSD AArch64 target configurations.
- Connects the backend to NetBSD linker emulation names and cpp builtin policy.
- `EXTRA_SPECS` extends the driver-spec table with `asm_cpu_spec` and NetBSD extras.

## Risks
- String-based driver specs are easy to break and hard to validate without end-to-end driver tests.
- Endianness-sensitive linker emulation selection is central to correct linking and ABI behavior.
- Conditional `#ifndef CC1_SPEC` / `CC1PLUS_SPEC` behavior means surrounding include order can affect final driver composition.

## Test/build signals
- This file is validated primarily through target-driver and link tests on NetBSD configurations.
- The explicit `NETBSD_ENTRY_POINT` and linker-emulation macros show it is part of the toolchain startup and link contract, not just preprocessing decoration.
