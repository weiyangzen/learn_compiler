# Research: sources/gcc/gcc/config/mips/vxworks.h

## Purpose
This header adapts the MIPS backend to VxWorks. It replaces assembler/linker/library specs with VxWorks variants, emits VxWorks OS builtins, disables small-data usage, suppresses generic `_mcount` profiling, and adds RTP PIC-specific assembler behavior.

## Important APIs/data structures
- `ASM_SPEC`: forwards endian/ISA/MIPS16/ABI/arch/tune options plus VxWorks subtarget assembler specs, defaulting `-G0`.
- `LINK_SPEC`: forwards endian/ISA options and appends `VXWORKS_LINK_SPEC`.
- `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`: redirect to VxWorks runtime specs.
- `TARGET_OS_CPP_BUILTINS()`: defines `CPU=MIPS64` or `CPU=MIPS32`, `MIPSEB`/`MIPSEL`, optional `SOFT_FLOAT`, then calls `VXWORKS_OS_CPP_BUILTINS()`.
- `SUBTARGET_CPP_SPEC`: set to `VXWORKS_ADDITIONAL_CPP_SPEC`.
- `MIPS_DEFAULT_GVALUE 0`: disables small-data sections by default.
- `FUNCTION_PROFILER VXWORKS_FUNCTION_PROFILER`: replaces generic profiling hook.
- `SUBTARGET_ASM_SPEC`: adds `-mvxworks-pic` for RTP PIC builds.
- `SUBTARGET_OVERRIDE_OPTIONS VXWORKS_OVERRIDE_OPTIONS`.

## Control flow
1. Driver/as/ld specs are redirected to VxWorks-specific fragments while preserving core MIPS option forwarding.
2. Preprocessor builtins publish CPU width, endian, and soft-float status, then delegate to VxWorks OS builtin handling.
3. Default small-data is disabled.
4. Profiling and option override hooks are replaced with VxWorks-specific implementations.
5. For `-mrtp` plus PIC mode, assembler options include `-mvxworks-pic`.

## Dependencies
- Depends heavily on VxWorks helper macros such as `VXWORKS_LINK_SPEC`, `VXWORKS_LIB_SPEC`, `VXWORKS_STARTFILE_SPEC`, `VXWORKS_ENDFILE_SPEC`, `VXWORKS_OS_CPP_BUILTINS`, `VXWORKS_ADDITIONAL_CPP_SPEC`, `VXWORKS_FUNCTION_PROFILER`, and `VXWORKS_OVERRIDE_OPTIONS`.
- Depends on core MIPS predicates such as `TARGET_64BIT`, `TARGET_BIG_ENDIAN`, and `TARGET_SOFT_FLOAT`.
- Included in an environment where `config/vxworks-dummy.h` and VxWorks config support exist.

## Integration points
- Full driver/link/runtime integration for VxWorks toolchains.
- Preprocessor integration for VxWorks-specific source conditionals.
- RTP PIC integration through `SUBTARGET_ASM_SPEC`.
- Profiling integration through the VxWorks replacement hook.

## Risks
- This file overrides many global specs; mismatches with VxWorks runtime layout or assembler expectations would break the toolchain broadly.
- The forced `-G0` policy and RTP PIC handling reflect VxWorks conventions and should not be generalized casually.
- `TARGET_OS_CPP_BUILTINS` defines `CPU=...`-style macros rather than the generic Unix-oriented set, so source compatibility can depend on these exact names.

## Test/build signals
- Driver and preprocessor traces should show VxWorks runtime specs and macros rather than generic ELF/Linux ones.
- RTP builds with PIC should pass `-mvxworks-pic` to the assembler.
- Link tests should resolve startfiles/libs/endfiles via VxWorks spec hooks.
- Object inspection should confirm default absence of `.sdata`.
