# Research: sources/binutils-gdb/gas/config/tc-tic6x.h

Source group: `group-000203-ef17a0915e82`
Grouped report: `Docs/researches/groups/group-000203-ef17a0915e82_research.md`

## `sources/binutils-gdb/gas/config/tc-tic6x.h`

Purpose: C6X target glue header wiring this backend into GAS through macros, target constants, per-frag/per-fix/per-segment extensions, and CFI/object-attribute hooks.

- Important symbols/config:
  - Target identity: `TARGET_ARCH bfd_arch_tic6x`, `TARGET_FORMAT` conditional on `target_big_endian`.
  - Parsing behavior: `DOUBLEBAR_PARALLEL`, `TC_PREDICATE_START_CHAR '['`, `TC_KEEP_OPERAND_SPACES 1`.
  - Per-segment state type `tic6x_segment_info_type` tracks execute packet assembly, labels, SPMASK, SPLOOP, unwind pointers, and personality dependency bits.
  - Per-frag state `tic6x_frag_info` distinguishes instruction frags from code-alignment frags and records fetch-packet crossing capability.
  - Per-fix state `tic6x_fix_info` carries `fix_adda` and PCR subtraction symbol `fix_subsy`.
  - Unwind state struct `tic6x_unwind_info` mirrors the state consumed/produced in `tc-tic6x.c`.

- Dependencies:
  - Includes `opcode/tic6x.h` and relies on GAS types like `fragS`, `fix`, `expressionS`, `segT`, `subsegT`, `symbolS`.

- Integration role:
  - Binds GAS hooks such as `md_after_parse_args`, `md_cleanup`, `md_do_align`, `md_finish`, `md_parse_name`, `tc_fix_adjustable`, `tc_frob_label`, `tc_unrecognized_line`, and CFI entrypoints to C6X implementations.
  - Enables Object Attributes v1 via `TC_OBJ_ATTR_v1`.
  - Declares `.cfi_*` support and C6X-specific DWARF defaults like `DWARF2_DEFAULT_RETURN_COLUMN` and `DWARF2_CIE_DATA_ALIGNMENT`.

- Risks:
  - Header and implementation must stay tightly synchronized, especially `TIC6X_NUM_UNWIND_REGS` and struct layouts used through GAS macros.
  - Macro-driven hook registration means small signature mismatches can break backend behavior in non-obvious ways.

- Study notes:
  - This file is the compact map of which GAS extension points the C6X backend actually overrides.
  - The segment/fix/frag structs are the key to understanding where backend state lives across assembly passes.
