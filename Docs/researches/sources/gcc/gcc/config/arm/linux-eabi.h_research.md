# Research: sources/gcc/gcc/config/arm/linux-eabi.h

## Purpose
This header defines the ARM GNU/Linux EABI target configuration. It combines BPABI policies with GNU/Linux and Android driver specs, dynamic linker selection, default ABI and float ABI choices, and FDPIC-aware linker behavior.

## Important APIs/data structures
- Builtin and ABI macros: `TARGET_OS_CPP_BUILTINS`, `TARGET_DEFAULT_FLOAT_ABI`, `ARM_DEFAULT_ABI`.
- Linker and loader selection: `TARGET_LINKER_EMULATION`, `TARGET_FDPIC_LINKER_EMULATION`, `SUBTARGET_EXTRA_LINK_SPEC`, `GLIBC_DYNAMIC_LINKER`, `MUSL_DYNAMIC_LINKER`, `LINK_SPEC`.
- Driver specs: `ASAN_CC1_SPEC`, `FDPIC_CC1_SPEC`, `CC1_SPEC`, `CC1PLUS_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`.
- Target hooks: `CLEAR_INSN_CACHE`, `ARM_TARGET2_DWARF_FORMAT`.

## Control flow
- Selects big-endian or little-endian linker emulation with `TARGET_BIG_ENDIAN_DEFAULT`.
- Chooses dynamic linker paths based on `mfloat-abi`, endianness, and `mfdpic`.
- Replaces BPABI’s generic `LINK_SPEC` with Linux/Android-specific linking rules.
- Uses `LINUX_OR_ANDROID_CC` and `LINUX_OR_ANDROID_LD` helper macros to branch between GNU/Linux and Android driver behavior.

## Dependencies
- Depends on the BPABI layer for shared ABI defaults and builtins.
- Uses GNU user and Android spec macros such as `GNU_USER_TARGET_*`, `ANDROID_*`, and `LINUX_TARGET_LINK_SPEC`.
- Relies on external runtime support for glibc, musl, FDPIC linkers, and lib1funcs cache flush implementations.

## Integration points
- Central ARM Linux EABI config used by the driver, preprocessor, linker specs, sanitizer behavior, and runtime startup file selection.
- Feeds both GNU/Linux and Android paths from one header.
- Coordinates with `uclinuxfdpiceabi.h` through the `FDPIC_CC1_SPEC`/linker-emulation hooks.

## Risks
- The file combines many policy layers, so a change in one spec fragment can unintentionally alter Linux, Android, glibc, musl, or FDPIC behavior.
- Dynamic linker defaults must stay synchronized with the chosen default float ABI.
- `CLEAR_INSN_CACHE` is intentionally poisoned with `not_used`; misuse elsewhere should fail loudly but can break unexpected call sites.

## Test/build signals
- Driver spec tests should cover glibc vs musl, hard vs soft float, endian variants, and Android vs GNU/Linux flows.
- Startup/endfile and library spec tests are important because this file overrides several default spec fragments.
- Sanitizer and FDPIC option tests help catch subtle command-line synthesis regressions.
