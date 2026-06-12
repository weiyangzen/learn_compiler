# Research: sources/gcc/gcc/config/mips/gnu-user.h

## Purpose
This header defines MIPS target behavior for GNU userspace systems, covering preprocess defines, PIC defaults, linker and assembler specs, native CPU detection wiring, driver self-specs, math/startup files, and local-label conventions.

## Important APIs/Data Structures
- Resets wide-character type defaults and object-declaration hooks.
- Sets `TARGET_DEFAULT` to `MASK_ABICALLS` and `MIPS_DEFAULT_GVALUE` to `0`.
- Defines `TARGET_OS_CPP_BUILTINS()` and `SUBTARGET_CPP_SPEC`.
- Redirects `SUBTARGET_CC1_SPEC`, `LINK_SPEC`, `SUBTARGET_ASM_SPEC`, `LIB_SPEC`, and `ENDFILE_SPEC`.
- Native CPU detection integration: `EXTRA_SPEC_FUNCTIONS` and `MARCH_MTUNE_NATIVE_SPECS`, gated on `__mips__`.
- Driver option normalization through `LINUX_DRIVER_SELF_SPECS` and `DRIVER_SELF_SPECS`.
- `LOCAL_LABEL_PREFIX` switches between `"$"` and `"."` based on `TARGET_OLDABI`.

## Control Flow
This header is spec-driven. During driver expansion, it injects endian defaults, ABI defaults, native CPU detection, and no-shared/PLT cleanup rules. During preprocessing it emits GNU userspace and `_GNU_SOURCE` builtins for C++. During assembly/linking it steers PIC-related assembler flags and dynamic-linker selection inherited from GNU-user macros.

## Dependencies
- Depends on generic GNU-user macros such as `GNU_USER_TARGET_*`, `NO_FPIE_AND_FPIC_SPEC`, and `MULTILIB_ABI_DEFAULT`.
- Optionally depends on `host_detect_local_cpu` from `driver-native.cc`.
- Uses MIPS backend hooks `mips_declare_object_name` and MIPS-target conditionals like `TARGET_OLDABI`.

## Integration Points
- Integrates with front-end preprocessing, driver spec expansion, assembler invocation, runtime library selection, and startup/endfile composition.
- Bridges MIPS-specific rules with generic GNU/Linux userspace support.

## Risks
- This header combines many cross-cutting driver rules; spec interactions between PIC, shared-state, PLT, ABI, endianness, and native detection are fragile.
- Native detection only exists on MIPS hosts, which creates behavior differences across build hosts.
- Label-prefix changes based on ABI can affect assembler/debugger expectations.

## Test/Build Signals
Useful signals are driver-spec tests for ABI/endian defaults and native detection, preprocessing tests for `_GNU_SOURCE`, and link tests covering PIC/shared/no-shared combinations.
