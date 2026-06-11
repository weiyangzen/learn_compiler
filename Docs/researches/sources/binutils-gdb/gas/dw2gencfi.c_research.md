# Research: sources/binutils-gdb/gas/dw2gencfi.c

Source group: `group-000208-d09d4e97c376`
Grouped report: `Docs/researches/groups/group-000208-d09d4e97c376_research.md`

## `sources/binutils-gdb/gas/dw2gencfi.c`
- Purpose: core implementation for parsing `.cfi_*` directives, storing unwind instructions per FDE, and emitting `.eh_frame`, `.debug_frame`, compact EH, and optionally `.sframe`.
- Important symbols/configuration: `cfi_pseudo_table`; FDE/CIE builders (`cfi_new_fde`, `cfi_end_fde`, `select_cie_for_fde`); emitters (`output_cie`, `output_fde`, `output_cfi_insn`, `cfi_finish`); feature macros such as `TARGET_USE_CFIPOP`, `CFI_DIFF_EXPR_OK`, `DWARF2_FDE_RELOC_SIZE`, `DWARF2_EH_FRAME_READ_ONLY`, `SUPPORT_COMPACT_EH`, `TARGET_MULTIPLE_EH_FRAME_SECTIONS`.
- Dependencies: `as.h`, `dw2gencfi.h`, `subsegs.h`, `dwarf2dbg.h`, `gen-sframe.h`, BFD relocation lookup, frag/fixup machinery, section APIs, listing support, and many target hooks (`tc_cfi_*`, `md_fix_up_eh_frame`, `support_sframe_p`, `md_reg_eh_frame_to_debug_frame`).
- Integration role: bridges parsed assembler directives and backend-generated unwind metadata into ABI-relevant binary sections; also shares section-selection logic with SFrame generation.
- Behavior highlights: deduplicates compatible CIEs, tracks per-fragment CFI state, supports pcrel/difference-expression encodings, propagates link-once semantics into generated debug/unwind sections, and emits target/compact-EH-specific headers when enabled.
- Risks: highly macro- and target-hook-driven; behavior changes materially by target defines. State is global (`all_fde_data`, `last_fde`, `dwcfi_hash`, section flags), so ordering and open/close correctness matter. Error handling catches many malformed directive cases, but unsupported encodings often degrade into assembler diagnostics late.
- Study notes: read in layers: directive parsing, FDE/CIE storage, section selection, final emission. The compact EH and multi-section paths materially complicate control flow.
