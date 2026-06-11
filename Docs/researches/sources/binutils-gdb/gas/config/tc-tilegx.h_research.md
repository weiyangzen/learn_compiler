# Research: sources/binutils-gdb/gas/config/tc-tilegx.h

Source group: `group-000203-ef17a0915e82`
Grouped report: `Docs/researches/groups/group-000203-ef17a0915e82_research.md`

## `sources/binutils-gdb/gas/config/tc-tilegx.h`

Purpose: Header-level integration for the TILE-Gx backend, defining GAS hook bindings, target format selection, alignment handling, fix payload type, and CFI defaults.

- Important symbols/config:
  - Target identity: `TARGET_ARCH bfd_arch_tilegx`, `TARGET_FORMAT tilegx_target_format()`.
  - Instruction granularity: `DWARF2_LINE_MIN_INSN_LENGTH 8`, `MAX_MEM_FOR_RS_ALIGN_CODE` sized around bundle length.
  - Fix payload: `TC_FIX_TYPE const struct tilegx_operand *`, allowing fixups to know which operand bitfield to rewrite.
  - Hook bindings for `HANDLE_ALIGN`, `TC_CONS_FIX_NEW`, `md_parse_name`, `tc_fix_adjustable`, `tc_unrecognized_line`, and CFI helpers.
  - `DIFF_EXPR_OK` enables section-relative differences to become PC-relative relocs.

- Dependencies:
  - Includes `opcode/tilegx.h`; relies on GAS core macro protocol and the runtime `tilegx_cie_data_alignment` variable.

- Integration role:
  - Declares that TILE-Gx has no machine-dependent relaxation phase here: `md_convert_frag` and `md_estimate_size_before_relax` are fatal if reached.
  - Connects alignment filling to `tilegx_handle_align` rather than generic byte fill.
  - Supplies DWARF defaults: return column 55, CFA setup hook, dynamic CIE data alignment.

- Risks:
  - The fix-data contract assumes the backend always stores either an operand pointer or `NULL`; misuse would corrupt `md_apply_fix`.
  - Because `md_section_align(seg,size)` is identity, alignment correctness depends on explicit bundle/alignment handling elsewhere.

- Study notes:
  - This file is short but important: it reveals TILE-Gx relies on eager emission plus post-hoc fix writing, not relaxation-driven instruction resizing.
