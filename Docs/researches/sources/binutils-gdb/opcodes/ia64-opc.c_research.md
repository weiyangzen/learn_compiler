# Research: sources/binutils-gdb/opcodes/ia64-opc.c

Source group: `group-000552-1ce4feaf70bd`
Grouped report: `Docs/researches/groups/group-000552-1ce4feaf70bd_research.md`

## `sources/binutils-gdb/opcodes/ia64-opc.c`
- Purpose: runtime access layer for IA-64’s compacted opcode tables. It converts between binary instructions and dynamically allocated `struct ia64_opcode` objects.
- Important symbols/config:
  - `ia64_templ_desc[16]` maps bundle templates to unit triplets like `MII`, `MLX`, `MMB`.
  - String/main/completer lookup helpers: `find_string_ent`, `find_main_ent`, `find_completer`.
  - `apply_completer` patches opcode bits from a completer-table entry.
  - `extract_op_bits` and `extract_op` decode a compact decision-state machine stored in `dis_table`.
  - `locate_opcode_ent` walks that state machine to find the best disassembly entry, tracking `priority`.
  - Public API: `ia64_dis_opcode`, `ia64_find_opcode`, `ia64_find_next_opcode`, `ia64_free_opcode`, `ia64_find_dependency`.
- Dependencies:
  - Includes `ia64-asmtab.h` and directly includes generated `ia64-asmtab.c`, which must define `ia64_strings`, `main_table`, `completer_table`, `dis_table`, `ia64_dis_names`, `dependencies`, `op_dependencies`.
  - Uses `libiberty` allocation helpers (`xmalloc`, `xstrdup`) and generic macros like `ARRAY_SIZE`.
  - Uses operand extraction callbacks via `elf64_ia64_operands`.
- Integration role:
  - Central bridge between generated tables and assembler/disassembler consumers.
  - Handles both text-to-opcode lookup with completer parsing and binary-to-opcode lookup with validation.
  - Enforces special semantic constraints during verification, e.g. `F2_EQ_F3` and `LEN_EQ_64MCNT`.
- Risks:
  - `ia64_dis_opcode` aborts if reconstructed completer bits do not match masked input; malformed/generated-table mismatches become hard failures, not soft errors.
  - `ia64_find_matching_opcode` mutates and dynamically allocates results; callers must free them correctly.
  - State-machine traversal is nontrivial and depends on encoded offsets and 15-bit sentinel conventions.
- Study notes:
  - This file is easiest to understand as two paths: disassembly (`locate_opcode_ent` -> `ia64_dis_opcode`) and assembly lookup (`ia64_find_opcode` -> `ia64_find_matching_opcode`).
  - The compact tables are treated as trusted generated data; most complexity comes from decoding them efficiently.
