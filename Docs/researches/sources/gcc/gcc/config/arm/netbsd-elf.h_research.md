# Research: sources/gcc/gcc/config/arm/netbsd-elf.h

## Purpose
This header configures ARM NetBSD for the older ELF/ATPCS-oriented path. It sets defaults for endianness, ABI, profiling, structure alignment, cache flushing, and NetBSD-specific linking behavior.

## Important APIs/data structures
- Default/ABI macros: `TARGET_ENDIAN_DEFAULT`, `TARGET_DEFAULT`, `ARM_DEFAULT_ABI`, `MULTILIB_DEFAULTS`.
- Builtin/spec macros: `TARGET_OS_CPP_BUILTINS`, `SUBTARGET_CPP_SPEC`, `SUBTARGET_EXTRA_ASM_SPEC`, `SUBTARGET_ASM_FLOAT_SPEC`, `SUBTARGET_EXTRA_SPECS`, `LINK_SPEC`.
- Type/layout policies: `SIZE_TYPE`, `PTRDIFF_TYPE`, `DEFAULT_STRUCTURE_SIZE_BOUNDARY`.
- Runtime hooks: `ARM_FUNCTION_PROFILER`, `CLEAR_INSN_CACHE`, `SYSARCH_ARM_SYNC_ICACHE`.

## Control flow
- Defaults to little-endian unless overridden externally.
- Uses ATPCS plus optional hard-float VFP assembler defaults.
- Emits NetBSD OS builtins only, without the EABI/BPABI additions from the newer header.
- Lowers structure size boundary from the usual ARM-compatible 32 bits to 8 bits to match NetBSD expectations, as documented in the long comment.

## Dependencies
- Depends on NetBSD target macros such as `NETBSD_OS_CPP_BUILTINS_ELF`, `NETBSD_CPP_SPEC`, and `NETBSD_LINK_SPEC_ELF`.
- Assumes `sysarch` support for icache synchronization.
- Uses ARM/ELF generic macros for PLT relocation and profiling helpers.

## Integration points
- Influences ABI-visible layout and type behavior for NetBSD ARM builds.
- Controls driver/linker specs and profiling call emission.
- Provides the platform-specific instruction-cache flush macro used by generated code or support libraries.

## Risks
- The structure alignment change is explicitly called out as a compatibility workaround with broad consequences for layout and performance.
- Profiling and cache-flush hooks are low-level OS ABI integrations that can fail at runtime if conventions drift.
- This header intentionally diverges from AAPCS-style defaults, so accidental mixing with EABI paths would be high risk.

## Test/build signals
- ABI/layout tests are especially important because of `DEFAULT_STRUCTURE_SIZE_BOUNDARY`.
- Specs and profiling tests should verify linker behavior and `__mcount` call emission.
- Runtime or assembly tests can validate the `sysarch` cache-flush sequence.
