# Research: sources/gcc/gcc/config/rs6000/vxworks.h

## Purpose
This header is the `rs6000` target configuration layer for PowerPC VxWorks. It supports two distinct environments: pre-VxWorks 7 systems with their own EABI-like conventions and VxWorks 7+ systems that deliberately resemble GNU/Linux configuration patterns.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()` defines CPU, ABI, endian-neutral PowerPC, and VxWorks-specific preprocessor symbols, with separate branches for pre-7 and VxWorks 7 targets.
- `CPP_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `CC1_SPEC`, `ASM_SPEC`, and `LINK_SPEC` form the driver interface for compiling and linking against VxWorks runtimes.
- `SUB3TARGET_OVERRIDE_OPTIONS` adjusts `g_switch_value` from `SDATA_DEFAULT_SIZE` and then invokes `VXWORKS_OVERRIDE_OPTIONS`.
- Pre-VxWorks 7 code overrides stack layout and ABI properties with macros like `RS6000_STARTING_FRAME_OFFSET`, `STACK_DYNAMIC_OFFSET`, `STACK_BOUNDARY`, `TARGET_DEFAULT`, `PROCESSOR_DEFAULT`, `BYTES_BIG_ENDIAN`, and `WORDS_BIG_ENDIAN`.
- VxWorks 7+ code overrides `DOT_SYMBOLS`, code model accessors, link-spec fragments, and exception data format via `ASM_PREFERRED_EH_DATA_FORMAT`.

## Control Flow
The file first establishes shared defaults, then splits sharply on `TARGET_VXWORKS7`. The common block chooses 32-bit or 64-bit defaults, emits builtin defines, configures multilib and profiling behavior, and sets stack-check policy. The pre-7 branch hardcodes a big-endian EABI-style world with dedicated frame and stack macros. The VxWorks 7 branch instead reuses more Linux-like behavior, exposing code-model selection and a PIC-sensitive EH encoding rule with an extra `TARGET_VXWORKS_RTP` guard for 64-bit RTP handling.

## Dependencies
- The file depends on VxWorks spec fragments and helper macros named `VXWORKS_*`, plus rs6000 globals like `rs6000_current_cmodel`.
- It consumes GCC state such as `g_switch_value`, `OPTION_SET_P`, `TARGET_64BIT`, `TARGET_SOFT_FLOAT`, `TARGET_VXWORKS_RTP`, and `flag_pic`.
- The EH encoding logic depends on DWARF constants such as `DW_EH_PE_indirect`, `DW_EH_PE_pcrel`, `DW_EH_PE_udata8`, `DW_EH_PE_sdata4`, and `DW_EH_PE_absptr`.

## Integration Points
- This header is the bridge from generic rs6000 backend logic into VxWorks toolchain expectations, including builtins, start files, libraries, profiling, stack probing, and linker relaxation for RTPs.
- The split design lets the same backend support both legacy VxWorks environments and newer Linux-like VxWorks 7 configurations.

## Risks
- The file combines two substantially different ABI environments under one name. Changes that look local can break either the legacy or VxWorks 7 path.
- Predefined macro compatibility is intentionally broad because system headers depend on nonstandard symbols like `CPU_FAMILY=PPC`, `__ppc`, and `__ppc__`.
- EH pointer encoding for 64-bit RTP versus DKM is subtle and failure-prone because the file is explicitly working around symbol-resolution hazards across loaded modules.

## Test/Build Signals
- Good build signals include correct defaulting to `-m64` or `-m32`, successful VxWorks startfile and library resolution, and acceptance of the emitted builtin macro set by system headers.
- The strongest negative signals are miscompiled stack frames on pre-7 targets or incorrect exception propagation and relocation behavior on VxWorks 7.
- Linker-relaxation behavior for RTPs is an expected integration signal because `VXWORKS_RELAX_LINK_SPEC` is explicitly enabled for that case.
