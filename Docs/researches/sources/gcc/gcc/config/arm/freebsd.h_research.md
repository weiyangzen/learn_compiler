# Research: sources/gcc/gcc/config/arm/freebsd.h

## Purpose
This header specializes the ARM target configuration for FreeBSD. It layers FreeBSD driver specs, ABI defaults, profiling behavior, cache flush support, and type conventions on top of the generic ARM ELF/BPABI setup.

## Important APIs/data structures
- Spec overrides: `SUBTARGET_CPP_SPEC`, `SUBTARGET_EXTRA_SPECS`, `SUBTARGET_EXTRA_ASM_SPEC`, `SUBTARGET_ASM_FLOAT_SPEC`, `LINK_SPEC`, `SUBTARGET_EXTRA_LINK_SPEC`.
- ABI and type defaults: `TARGET_DEFAULT_FLOAT_ABI`, `ARM_DEFAULT_ABI`, `TARGET_DEFAULT`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, `MAX_SYNC_LIBFUNC_SIZE`.
- FreeBSD-specific hooks: `SUBTARGET_OVERRIDE_INTERNAL_OPTIONS`, `ARM_FUNCTION_PROFILER`, `CLEAR_INSN_CACHE`, `ASM_OUTPUT_DEF`, `NEED_INDICATE_EXEC_STACK`, `ARM_TARGET2_DWARF_FORMAT`.

## Control flow
- Chooses endian defaults and linker emulation based on `TARGET_BIG_ENDIAN_DEFAULT`.
- Selects hard-float or soft-float assembler defaults depending on `TARGET_FREEBSD_ARM_HARD_FLOAT`.
- Builds a FreeBSD-specific `LINK_SPEC` that handles shared/static linking, the dynamic linker, rpath/soname options, hash style, and endian flags.
- For FreeBSD versions before 11, disables unaligned access and emits a warning if the option was requested.

## Dependencies
- Depends on FreeBSD generic macros such as `FBSD_CPP_SPEC`, `FBSD_DYNAMIC_LINKER`, `FBSD_LINK_PG_NOTE`, and `FBSD_TARGET_OS_CPP_BUILTINS`.
- Uses BPABI support via `TARGET_BPABI_CPP_BUILTINS`.
- Assumes the system provides `sysarch` for instruction-cache synchronization.

## Integration points
- Controls the driver-visible linker and assembler behavior for FreeBSD ARM targets.
- Defines preprocessor builtins for both FreeBSD and BPABI expectations.
- Affects generated profiling calls, cache management, exec-stack notes, and DWARF encoding conventions.

## Risks
- The FreeBSD version gate for unaligned access can drift from kernel reality.
- Profiling and cache-flush hooks depend on platform ABIs and syscalls; small calling convention errors are high impact.
- Spec strings are complex and combine generic FreeBSD behavior with ARM endianness and ABI rules.

## Test/build signals
- FreeBSD target driver/spec tests should validate the dynamic linker path, emulation, and endianness flags.
- ABI and preprocessor tests should confirm the selected float ABI and BPABI/FreeBSD builtins.
- Runtime-oriented tests for profiling and cache flush behavior are valuable because failures are not obvious at compile time.
