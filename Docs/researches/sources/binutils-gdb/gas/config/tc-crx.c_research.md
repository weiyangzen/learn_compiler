# Research: sources/binutils-gdb/gas/config/tc-crx.c

Source group: `group-000178-9e3acfebfd79`
Grouped report: `Docs/researches/groups/group-000178-9e3acfebfd79_research.md`

## `sources/binutils-gdb/gas/config/tc-crx.c`
Purpose: CRX GAS backend for instruction parsing, operand classification, encoding, reloc generation, and branch relaxation for CRX ELF objects.

Important symbols/configuration:
- Backend state mirrors CR16 structure: `crx_inst_hash`, register/coprocessor hash tables, `instruction`, `output_opcode`, `relocatable`, `ins_parse`.
- Relaxation table `md_relax_table` covers `bCC`, `bal`, and `cmpbr`/`bcop` growth.
- Parsing pipeline: `md_assemble` -> `parse_insn`/`parse_operands` -> `assemble_insn` -> `print_insn`.
- Operand processing: `process_label_constant`, `set_operand`, `parse_operand`, `preprocess_reglist`.
- Relocation/fixup hooks: `crx_force_relocation`, `tc_gen_reloc`, `md_estimate_size_before_relax`, `md_convert_frag`, `md_apply_fix`.
- Instruction-specific adjustments: `handle_LoadStor`, `get_cinv_parameters`, `adjust_if_needed`, `warn_if_needed`.

Dependencies:
- GAS core APIs and DWARF hook.
- CRX opcode/register metadata from `opcode/crx.h`.
- ELF relocation constants from `elf/crx.h`.

Integration role:
- Provides CRX-specific opcode-template matching and relocation selection such as `REL8/16/24/32`, `IMM16/32`, `REGREL12/22/28/32`, `ABS32`.
- Supports register-list syntax by converting `{...}` lists into bitmask immediates before normal operand parsing.
- Uses assembler relaxation for variable-size branches.

Risks:
- Like CR16, this code depends on global mutable backend state and opcode-table ordering.
- `preprocess_reglist` mixes syntax transformation, semantic validation, and instruction-type branching; errors here affect push/pop-like encodings materially.
- `check_range` has CRX-specific mapped immediate rules (`DISPU4`, `CST4`, upper-64KB mapping) that are easy to break if opcode flags change.
- `handle_LoadStor` identifies subfamilies by textual patterns such as `")+”` and `"$"`, so syntax changes would be brittle.
- `md_apply_fix` is intentionally limited because `linkrelax` is enabled; assumptions about which relocations reach it are important.

Study notes:
- Compare against CR16: the overall architecture is similar, but CRX adds coprocessor registers, mapped immediates, and register-list preprocessing.
- The most useful tables to inspect next are `crx_instruction`, `crx_optab`, `crx_cst4_map`, and register tables in `opcode/crx.h`.
