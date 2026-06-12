# Research: sources/gcc/gcc/config/pa/elf.h

## Purpose
This header adapts the HPPA backend to ELF toolchains. It switches object-format markers, start/end CRT specs, section directives, and symbol import/export emission so PA-RISC code can be assembled and linked correctly in ELF mode.

## Important APIs/data structures
- Object-format markers and CRT specs: `OBJ_ELF`, `STARTFILE_SPEC`, `ENDFILE_SPEC`.
- Section directives: `TEXT_SECTION_ASM_OP`, `DATA_SECTION_ASM_OP`, `BSS_SECTION_ASM_OP`.
- File-start hook: `TARGET_ASM_FILE_START pa_elf_file_start`.
- Function and external symbol directives: `ASM_DECLARE_FUNCTION_NAME`, `ASM_OUTPUT_EXTERNAL`, `ASM_OUTPUT_EXTERNAL_REAL`, `ASM_OUTPUT_EXTERNAL_LIBCALL`.
- `MAX_OFILE_ALIGNMENT` limits user-requested alignment by object-format capability.

## Control flow
The file is macro-driven. During assembly output, public functions are emitted with `.EXPORT ...,ENTRY`, external references are forced through `.IMPORT`, and library calls are encoded before import emission when necessary. Link-driver flow uses the custom start/end specs.

## Dependencies
- Depends on PA backend helpers such as `pa_elf_file_start`, `pa_hpux_asm_output_external`, and `pa_encode_label`.
- Assumes GCC ELF support infrastructure for default label/type handling but overrides HPPA-specific symbol import/export semantics.

## Integration points
- Layers onto the generic PA backend and is selected by ELF subtargets.
- Shares `pa_hpux_asm_output_external` with non-ELF configurations, but switches the import flavor from SOM `CODE` to ELF `ENTRY` for functions.
- Coordinates with `pa-protos.h` declarations and PA assembler-output code in the main backend.

## Risks
- The comments note that missing `.IMPORT` directives can crash the HP linker, so symbol emission correctness is operationally critical.
- The file mixes HPPA-specific assembler syntax with ELF semantics; regressions here may only surface at assembler/linker time, not at compile time.

## Test/build signals
- Build signals include successful assembly of exported functions and imports under ELF.
- Link-level tests should confirm correct handling of external functions, data imports, and alignment-limited objects.
