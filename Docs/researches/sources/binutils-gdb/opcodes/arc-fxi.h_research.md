# Research: sources/binutils-gdb/opcodes/arc-fxi.h

Source group: `group-000536-faa9691368ea`
Grouped report: `Docs/researches/groups/group-000536-faa9691368ea_research.md`

## `sources/binutils-gdb/opcodes/arc-fxi.h`
- Purpose: large generated-style collection of ARC operand insert/extract helpers for immediate fields, aligned branch offsets, short-form operands, and LIMM placeholders.
- Important symbols: paired `insert_*` / `extract_*` functions such as `insert_uimm6_20`, `extract_simm12_20`, `insert_simm21_a32_5`, `extract_uimm7_13_s`, plus placeholder no-op handlers like `insert_limm` / `extract_limm` and `insert_limm_s` / `extract_limm_s`.
- Dependencies: uses `_()` for translated diagnostics and `bool`/`ATTRIBUTE_UNUSED`; intended to be included where ARC operand descriptors reference these helpers.
- Integration role: low-level bitfield codec library for ARC assembler/disassembler tables. Operand descriptors in ARC opcode metadata can point to these helpers instead of relying on generic shift/mask extraction.
- Risks: many helpers assume aligned targets and report errors only through `errmsg`; callers must check that channel. Since this is repetitive bit-manipulation code, copy/paste or generator bugs can be systematic. Placeholder LIMM helpers returning zero/no-op are only safe if higher-level logic handles LIMM specially, which `arc-dis.c` does.
- Study notes: comments encode the exact mask and instruction bit layout for each helper, making this file useful as the concrete bitfield reference. For disassembly study, focus on extractors used by PC-relative and aligned operands first.
