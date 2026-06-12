# Research: sources/gcc/gcc/config/sh/linux.h

## Purpose
This header defines the SH Linux ELF subtarget behavior. It sets exception/unwind defaults, dynamic linker selection, profiling sequences, synchronization libfunc registration, and Linux-specific option overrides.

## Important APIs/Data Structures
- Runtime macros: `DWARF2_UNWIND_INFO`, `SUBTARGET_CPP_SPEC`, `TARGET_OS_CPP_BUILTINS`, and `TARGET_DEFAULT`.
- Dynamic-linker composition: `MUSL_DYNAMIC_LINKER_E`, `MUSL_DYNAMIC_LINKER_FP`, `MUSL_DYNAMIC_LINKER`, and `GLIBC_DYNAMIC_LINKER`.
- Linker specs: `SUBTARGET_LINK_EMUL_SUFFIX` and `SUBTARGET_LINK_SPEC`.
- Profiling hook: `FUNCTION_PROFILER` emits inline SH assembly for `mcount`, including PIC and non-PIC variants.
- Backend hooks: `TARGET_ASM_FILE_END`, `TARGET_INIT_LIBFUNCS`, and `SUBTARGET_OVERRIDE_OPTIONS`.

## Control Flow
- Preprocessor and driver-spec logic select endianness suffixes, FDPIC suffixes, and hard-float versus nofpu dynamic linker names.
- `FUNCTION_PROFILER` emits different literal-loading sequences depending on `flag_pic`.
- `SUBTARGET_OVERRIDE_OPTIONS` sets default atomic models for SH3 and SH1 when the user did not specify one, and forces `-musermode` on unless explicitly overridden.

## Dependencies
- Depends on generic GNU/Linux helper macros such as `GNU_USER_TARGET_OS_CPP_BUILTINS` and `GNU_USER_DYNAMIC_LINKER`.
- Uses SH option predicates like `TARGET_SH3`, `TARGET_SH1`, `TARGET_USERMODE`, and `OPTION_SET_P`.
- Calls backend hook implementation `sh_init_sync_libfuncs` and `file_end_indicate_exec_stack`.

## Integration Points
- Layers on top of SH ELF support to specialize Linux builds for glibc, musl, and FDPIC cases.
- Influences generated profiling stubs, unwind metadata expectations, and the default atomic runtime strategy.
- Exposes Linux/POSIX preprocessor defines to user code via the SH target port.

## Risks
- Dynamic linker string construction is intricate and easy to break for uncommon CPU/FPU/FDPIC combinations.
- The default atomic-model selection is target-specific policy hidden in a header, so it can change code generation without an explicit user flag.
- The profiler sequence is handwritten assembly and sensitive to PIC relocation rules and calling conventions.

## Test/Build Signals
- Link tests should cover glibc and musl, big-endian and little-endian, hard-float and nofpu, and FDPIC versus non-FDPIC builds.
- Runtime validation should include profiling-enabled code and Linux atomics on SH1/SH3 defaults.
- Backend build tests should confirm unwind tables and executable-stack markers are emitted as expected.
