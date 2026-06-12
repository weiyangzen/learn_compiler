# Research: sources/gcc/gcc/config/pa/som.h

## Purpose
This header adapts the PA backend for HP SOM object format and assembler/linker behavior. It adds SOM-specific dependency parsing, symbol import/export syntax, function-parameter descriptors, section directives, weak/comdat policy, and collect2/unwind integration.

## Important APIs/Data Structures
- `TARGET_SOM = 1`, `LDD_SUFFIX`, and `PARSE_LDD_OUTPUT`.
- `ASM_DECLARE_FUNCTION_NAME`: large macro that emits `.EXPORT`/`.PARAM` records plus argument and return descriptors.
- File/section hooks: `TARGET_ASM_FILE_START`, `TARGET_ASM_INIT_SECTIONS`, `DATA_SECTION_ASM_OP`, `BSS_SECTION_ASM_OP`.
- External symbol hooks: `ASM_OUTPUT_EXTERNAL`, `ASM_OUTPUT_EXTERNAL_REAL`, `ASM_OUTPUT_EXTERNAL_LIBCALL`.
- Destructor/runtime hooks: `DO_GLOBAL_DTORS_BODY`, `TARGET_ASM_TM_CLONE_TABLE_SECTION`, `EH_FRAME_THROUGH_COLLECT2`.
- Weak/one-only policy: `TARGET_SUPPORTS_WEAK`, `SUPPORTS_SOM_COMDAT`, `SUPPORTS_ONE_ONLY`, `MAKE_DECL_ONE_ONLY`, `ASM_WEAKEN_DECL`.

## Control Flow
- Shared-library discovery logic is encoded in `PARSE_LDD_OUTPUT`, which filters `chatr` output into usable dependency entries.
- Function declaration emission walks the first four arguments, classifies FP vs GP passing, handles varargs, and emits return descriptors.
- External references and libcalls are forcibly imported because SOM tools require explicit symbol typing.
- One-only handling branches on whether GAS weak or SOM COMDAT support is available; uninitialized data falls back to commons.

## Dependencies
- Builds directly on `pa.h` and relies on PA helper functions such as `pa_hpux_asm_output_external`, `pa_function_arg_size`, and `pa_som_*` section/file hooks.
- Tied to HP assembler and linker SOM semantics, including `.IMPORT`, `.EXPORT`, `.NSUBSPA`, and collect2 behavior.

## Integration Points
- Central ABI/object-format overlay for SOM-based PA targets.
- Directly affects assembly syntax, symbol typing, constructor/destructor execution, and weak/COMDAT semantics.
- Interacts with collect2, libgcc destructor support, and shared-library path stripping.

## Risks
- The function-declaration macro is complex and ABI-sensitive; argument descriptor mismatches would break interop with HP tools.
- Weak semantics differ materially from ELF; undefined weak and weak alias behavior are intentionally restricted.
- `PARSE_LDD_OUTPUT` depends on brittle `chatr` text formats.

## Test/Build Signals
- SOM assembler/link tests, particularly cross-object calls and library calls, are essential.
- C++ one-only/weak/COMDAT tests are relevant because this file implements partial substitutes for ELF behavior.
- Constructor/destructor execution and DWARF frame emission through collect2 are important runtime signals.
