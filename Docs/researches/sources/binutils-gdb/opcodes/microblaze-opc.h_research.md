# Research: sources/binutils-gdb/opcodes/microblaze-opc.h

Source group: `group-000565-13b1c0951d5b`
Grouped report: `Docs/researches/groups/group-000565-13b1c0951d5b_research.md`

## `sources/binutils-gdb/opcodes/microblaze-opc.h`
- Purpose: central MicroBlaze opcode metadata source. It defines operand-kind constants, opcode masks, the `op_code_struct` schema, and the full `microblaze_opcodes` table used by the disassembler.
- Important symbols/configuration: `INST_TYPE_*` constants drive operand formatting; `INST_PC_OFFSET` vs `INST_NO_OFFSET` annotate immediate interpretation; `OPCODE_MASK_*` macros describe decode granularity; `MAX_OPCODES` sizes the table; `microblaze_opcodes[]` binds mnemonic, operand form, mask/match bits, instruction enum, semantic class, and delay-slot behavior.
- Dependencies: includes `microblaze-opcm.h` for instruction enums and field/register constants.
- Integration role: this is the single metadata backbone for MicroBlaze decode. `microblaze-dis.c` does a straight linear scan over this table and trusts its `inst_type`, `instr_type`, `delay_slots`, and masking information.
- Risks: this header defines storage (`microblaze_opcodes`, `register_prefix`, etc.) rather than only declaring it, so multi-translation-unit inclusion would create multiple-definition hazards unless build usage is tightly controlled; several pseudo-instruction aliases (`nop`, `la`, `not`, `sub`, etc.) appear after earlier real encodings, so a first-match linear decoder will typically print the canonical earlier opcode rather than the alias.
- Study notes: the table mixes real ISA instructions and assembler/disassembler aliases. For understanding decode behavior, ordering matters as much as mask specificity because lookup is first-match, not “best-match”.
