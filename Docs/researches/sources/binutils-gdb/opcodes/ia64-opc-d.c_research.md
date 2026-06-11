# Research: sources/binutils-gdb/opcodes/ia64-opc-d.c

Source group: `group-000551-ed87c7765c39`
Grouped report: `Docs/researches/groups/group-000551-ed87c7765c39_research.md`

## `sources/binutils-gdb/opcodes/ia64-opc-d.c`
Purpose: small table of `IA64_TYPE_DYN` opcode patterns used for dynamically resolved/ambiguous instruction families.

Important symbols/configuration:
- `ia64_opcodes_d[]` contains minimal rows for `add`, `break`, `chk.s`, `hint`, `mov`, and `nop`.
- All rows have zero opcode/mask fields and rely on type `IA64_TYPE_DYN` plus operand signatures.

Dependencies:
- Implicitly depends on `struct ia64_opcode` and operand enums already visible in surrounding build context.

Integration role:
- `ia64-gen` ingests these rows for naming/dependency purposes but explicitly excludes `IA64_TYPE_DYN` from reverse disassembler table generation.

Risks:
- Because opcode bits are zeroed, these rows are not normal encodings; misuse outside the intended dynamic-resolution path would be wrong.
- The file lacks its own include in the shown snippet, so it relies on inclusion context from `ia64-gen.c`.

Study notes:
- This is a metadata table more than an encoding table.
- Useful to remember when tracing why some mnemonics exist in dependency logic but not as direct decode leaves.
