# Research: sources/gcc/gcc/config/pa/pa-netbsd.h

## Purpose
This header configures the PA backend for NetBSD/ELF. It sets NetBSD predefines and driver specs, enforces ELF/GAS-style label emission, reuses Linux-like file-start handling, and adjusts core language types for easier hppa64 compatibility.

## Important APIs/data structures
- NetBSD-specific preprocessing and link specs: `TARGET_OS_CPP_BUILTINS`, `CPP_SPEC`, `EXTRA_SPECS`, `NETBSD_ENTRY_POINT`, `LINK_SPEC`.
- Output behavior: `NO_DEFERRED_PROFILE_COUNTERS`, `STRING_ASM_OP`, section directives, `TARGET_ASM_FILE_START pa_linux_file_start`, `LOCAL_LABEL_PREFIX "."`.
- ELF-style internal-label and jump-table macros: `ASM_OUTPUT_ADDR_VEC_ELT`, `ASM_OUTPUT_ADDR_DIFF_ELT`, `ASM_DECLARE_FUNCTION_NAME`, `GLOBAL_ASM_OP`.
- External-libcall globalization via `ASM_OUTPUT_EXTERNAL_LIBCALL`.
- Type overrides: `SIZE_TYPE`, `PTRDIFF_TYPE`.

## Control flow
The control path is mostly in assembler-output macros: labels are emitted in ELF style, jump tables use `.L` local labels, and external libcalls are label-encoded then globalized. Driver flow is delegated to NetBSD-provided spec macros.

## Dependencies
- Depends on NetBSD target support macros such as `NETBSD_OS_CPP_BUILTINS_ELF`, `NETBSD_CPP_SPEC`, and `NETBSD_LINK_SPEC_ELF`.
- Reuses PA helpers `pa_linux_file_start` and `pa_encode_label`.

## Integration points
- Sits conceptually close to `pa-linux.h`, reusing much of the ELF/GAS behavior but deferring OS specs to NetBSD macros.
- Influences both assembler emission and front-end visible macro environment for NetBSD HPPA.

## Risks
- The hybrid reuse of `pa_linux_file_start` for NetBSD is pragmatic but creates coupling between Linux and NetBSD subtargets.
- Type-size overrides are motivated by hppa64 compatibility; accidental changes would affect ABI-visible typedefs.

## Test/build signals
- Good signals include correct NetBSD builtins, correct ELF-style local labels/jump tables, and successful linking through NetBSD specs.
- ABI tests should confirm `size_t` and `ptrdiff_t` match the expected NetBSD HPPA definitions.
