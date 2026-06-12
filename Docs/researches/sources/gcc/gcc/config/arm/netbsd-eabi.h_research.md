# Research: sources/gcc/gcc/config/arm/netbsd-eabi.h

## Purpose
This header defines the ARM NetBSD EABI configuration. It combines NetBSD-specific specs and types with AAPCS-Linux ABI defaults, BPABI builtins when applicable, and DWARF-based unwinding policy.

## Important APIs/data structures
- Multilib and emulation macros: `MULTILIB_DEFAULTS`, `TARGET_LINKER_EABI_SUFFIX_*`, `TARGET_LINKER_EMULATION`, `TARGET_LINKER_BIG_EMULATION`, `TARGET_LINKER_LITTLE_EMULATION`.
- ABI/unwind macros: `ARM_DEFAULT_ABI`, `ARM_UNWIND_INFO`, `DWARF2_UNWIND_INFO`.
- Builtin/spec hooks: `TARGET_OS_CPP_BUILTINS`, `SUBTARGET_CPP_SPEC`, `SUBTARGET_EXTRA_ASM_SPEC`, `SUBTARGET_EXTRA_SPECS`, `LINK_SPEC`.
- Type overrides: `WCHAR_TYPE`, `SIZE_TYPE`, `PTRDIFF_TYPE`.

## Control flow
- Chooses linker emulation from target endianness and current/default float ABI.
- Emits BPABI C++ builtins only for AAPCS-based configurations.
- Adds `__ARM_DWARF_EH__` when DWARF2 unwinding is active.
- Constructs assembler and linker specs with NetBSD-specific fragments and an EABI suffix selection helper.

## Dependencies
- Depends on NetBSD macros such as `NETBSD_OS_CPP_BUILTINS_ELF`, `NETBSD_CPP_SPEC`, and `NETBSD_SUBTARGET_EXTRA_SPECS`.
- Uses BPABI support conditionally.
- Relies on GCC target option state for ABI and float-ABI selection.

## Integration points
- Governs the driver-visible linker emulation naming for NetBSD ARM EABI.
- Shapes front-end predefined macros and unwinding model.
- Supplies spec helper names through `SUBTARGET_EXTRA_SPECS` for later substitution in driver/linker command strings.

## Risks
- Linker emulation suffix synthesis is subtle and combines ABI and float-ABI state.
- There is a visible typo-like string in `LINK_SPEC` (`linker_liitle_emulation`), which is a noteworthy maintenance hazard if not intentionally matched elsewhere.
- Mixing BPABI and NetBSD compatibility choices can create ABI confusion if include ordering changes.

## Test/build signals
- Specs tests should validate emulation names for endian and float-ABI combinations.
- Preprocessor and unwind tests should confirm `__ARM_DWARF_EH__` and NetBSD/BPABI builtin behavior.
- Multilib default checks should confirm `mabi=aapcs-linux`.
