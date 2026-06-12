# Research: sources/gcc/gcc/config/rs6000/sysv4.h

## Purpose
This header is the main System V.4 ELF target configuration layer for GCC's `rs6000` backend. It sets the default ABI model, endianness policy, section layout, driver specs, and many target hooks used to compile PowerPC code for SysV-style environments and several OS or board variants selected through `-mcall-*` and related options.

## Important APIs/Data Structures
- `SUBTARGET_OVERRIDE_OPTIONS` is the central option-resolution macro. It maps `rs6000_abi_name` to ABI values such as `ABI_V4` or `ABI_AIX`, resolves `rs6000_sdata`, and rejects incompatible combinations involving `-mrelocatable`, `-msdata`, `-fPIC`, `-msecure-plt`, and `-mpltseq`.
- Driver spec macros such as `ASM_SPEC`, `CC1_SPEC`, `LINK_SPEC`, `CPP_SPEC`, `STARTFILE_SPEC`, `LIB_SPEC`, and `ENDFILE_SPEC` dispatch to board or OS-specific sub-specs.
- Target hooks are rebound to ELF implementations, including `TARGET_ASM_INIT_SECTIONS`, `TARGET_ASM_RELOC_RW_MASK`, `TARGET_ASM_SELECT_RTX_SECTION`, `TARGET_ASM_CONSTRUCTOR`, `TARGET_ASM_DESTRUCTOR`, `TARGET_ENCODE_SECTION_INFO`, `TARGET_IN_SMALL_DATA_P`, `TARGET_ASM_FILE_END`, and `TARGET_ASAN_SHADOW_OFFSET`.
- Section and layout macros define `.text`, `.data`, `.bss`, `.init`, `.fini`, `.got`, `.got1/.got2`, `.sdata`, `.sdata2`, and `.sbss` handling.
- `SUBTARGET_EXTRA_SPECS` is a large registry of named spec fragments for ADS, Yellowknife, MVME, simulator, FreeBSD, Linux, NetBSD, and OpenBSD variants.

## Control Flow
The header's main control flow is compile-time macro branching. `SUBTARGET_OVERRIDE_OPTIONS` runs as an ordered validation pipeline: choose ABI, choose small-data mode, normalize invalid combinations, force minimal TOC or PIC-related behavior when required, and surface configuration errors through `error(...)`. Later driver specs select variant-specific fragments based on options like `mads`, `myellowknife`, `mmvme`, `msim`, and `mcall-*`. Endianness is funneled through `ENDIAN_SELECT(...)`, while the musl include-order override only activates under `DEFAULT_LIBC == LIBC_MUSL`.

## Dependencies
- Direct dependencies are backend globals and enums such as `rs6000_current_abi`, `rs6000_isa_flags`, `rs6000_sdata`, `secure_plt`, `rs6000_pltseq`, `flag_pic`, and ABI or option-mask constants referenced by name.
- The file expects assembler capability feature macros like `HAVE_AS_REL16`, `HAVE_AS_PLTSEQ`, and `HAVE_GAS_MAX_SKIP_P2ALIGN`.
- It also depends on GNU user spec fragments such as `GNU_USER_TARGET_*`, FreeBSD fragments such as `FBSD_*`, and the target hook table via `targetm`.

## Integration Points
- This header is the integration layer between GCC's generic driver/spec machinery and the `rs6000` ELF backend.
- The target hook rebinding connects middle-end section selection, constructor emission, EH encoding, and ASan shadow layout to rs6000-specific ELF helpers.
- OS and board selection flows through the spec registry, so the file effectively multiplexes multiple runtime environments from one backend configuration.

## Risks
- The option-resolution macro is dense and stateful. Small edits can silently change ABI, small-data, PIC, or TOC defaults across many subtargets.
- Several behaviors depend on external assembler support. If `-msecure-plt` or `-mpltseq` is exposed without matching assembler capability, the file intentionally emits errors.
- The same header mixes 32-bit SysV, Linux, BSD, simulator, and board-specific policies. That raises regression risk when changing shared defaults like `MULTILIB_DEFAULTS`, `DEFAULT_ASM_ENDIAN`, or `LINK_SPEC`.
- Musl include-order overrides are buried at the end and only apply under one libc configuration, so they are easy to overlook during refactors.

## Test/Build Signals
- Positive build signals are mostly indirect: successful option parsing through `SUBTARGET_OVERRIDE_OPTIONS`, accepted driver specs, and assembly/link steps that understand the emitted ELF section directives and linker flags.
- Negative signals are explicit `error(...)` calls for incompatible option combinations.
- The file declares `TARGET_USES_SYSV4_OPT 1`, which is a build-time signal that the backend expects the associated option description set to stay in sync.
