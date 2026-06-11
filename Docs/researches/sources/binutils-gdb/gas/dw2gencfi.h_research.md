# Research: sources/binutils-gdb/gas/dw2gencfi.h

Source group: `group-000208-d09d4e97c376`
Grouped report: `Docs/researches/groups/group-000208-d09d4e97c376_research.md`

## `sources/binutils-gdb/gas/dw2gencfi.h`
- Purpose: public interface and shared data model for CFI generation.
- Important symbols: `cfi_pseudo_table`, `cfi_finish`, backend entry points like `cfi_add_CFA_*`, state structs `cfi_escape_data`, `cfi_insn_data`, `frch_cfi_data`, `fde_entry`, and section flags `CFI_EMIT_*`.
- Configuration macros: `SUPPORT_FRAME_LINKONCE`, `SUPPORT_COMPACT_EH`, `TARGET_MULTIPLE_EH_FRAME_SECTIONS`, `MULTIPLE_FRAME_SECTIONS`, plus target hook defaults for `tc_cfi_frame_initial_instructions`, `tc_cfi_startproc`, `tc_cfi_endproc`.
- Dependencies: `dwarf2.h` for DWARF constants and expression types; relies on assembler core types like `symbolS`, `segT`, `offsetT`, `bfd_byte`.
- Integration role: defines the ABI between generic CFI code and target backends, especially for custom unwind initialization and extra per-FDE/CIE fields.
- Risks: structure layout is conditional on compile-time macros, so any consumer must be built with the exact same feature defines.
- Study notes: this header is the compact map for understanding `dw2gencfi.c` data flow and target extension points.
