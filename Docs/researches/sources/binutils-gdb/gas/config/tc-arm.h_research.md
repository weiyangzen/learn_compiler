# Research: sources/binutils-gdb/gas/config/tc-arm.h

Source group: `group-000177-d77c74ba8dea`
Grouped report: `Docs/researches/groups/group-000177-d77c74ba8dea_research.md`

## `sources/binutils-gdb/gas/config/tc-arm.h`
- Purpose: ARM GAS target configuration header. It binds generic GAS hooks/macros to ARM-specific implementations, selects object formats, controls symbol/frag metadata, relocation policy, DWARF defaults, ELF section behavior, and predication/mapping state tracking.
- Important symbols/configuration: `TARGET_ARCH bfd_arch_arm`; `TARGET_FORMAT` varies by `OBJ_COFF`/`OBJ_ELF` and endianness; `LABELS_WITHOUT_COLONS` is gated by `codecomposer_syntax`; ARM/Thumb symbol flags live in `TC_SYMFIELD_TYPE` with `ARM_FLAG_THUMB`, `ARM_FLAG_INTERWORK`, `THUMB_FLAG_FUNC`; `struct arm_frag_type` tracks `thumb_mode` and ELF mapping symbols; ELF-only `struct arm_segment_info_type` tracks `mapstate`, unwind dependency emission, and current predication state.
- Dependencies: relies on GAS core types/hooks (`fix`, `frag`, `expressionS`, `symbolS`), BFD relocation enums (`BFD_RELOC_ARM_*`, `BFD_RELOC_32`), ELF symbol flags (`BSF_FUNCTION`), and many ARM backend functions declared here such as `arm_force_relocation`, `arm_relax_frag`, `arm_handle_align`, `mapping_state`.
- Integration role: this file is the contract between generic assembler flow and ARM backend code. Macros like `TC_FORCE_RELOCATION*`, `TC_CONS_FIX_NEW`, `HANDLE_ALIGN`, `md_post_relax_hook`, `obj_frob_symbol`, and DWARF hooks decide when ARM-specific logic runs during parse, relaxation, symbol finalization, and emission.
- Risks: behavior is heavily split by `OBJ_ELF`/`OBJ_COFF`/`TE_PE`; Thumb-vs-Arm symbol semantics are subtle, especially `THUMB_IS_FUNC` and forced `R_ARM_REL32` handling; relocation macros combine generic and ARM-specific conditions, so small changes can alter linker-visible output; mapping state and alignment interact to choose ARM vs Thumb NOP padding.
- Study notes: trace how `ARM_SET_THUMB`/`THUMB_IS_FUNC` propagate into relocation decisions; follow ELF-only mapping state (`MAP_DATA`, `MAP_ARM`, `MAP_THUMB`) to understand `$a/$t/$d` symbol emission; compare `TC_START_LABEL` and `TC_START_LABEL_WITHOUT_COLON` for syntax edge cases.
