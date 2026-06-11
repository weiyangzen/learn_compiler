# Research: sources/binutils-gdb/opcodes/ia64-opc-a.c

Source group: `group-000551-ed87c7765c39`
Grouped report: `Docs/researches/groups/group-000551-ed87c7765c39_research.md`

## `sources/binutils-gdb/opcodes/ia64-opc-a.c`
Purpose: source opcode table for IA-64 A-unit instructions.

Important symbols/configuration:
- Local macros define bitfield encoders/masks (`bImm14`, `bR3a`, `bX2a`, `bX4`, etc.) and composite opcode constructors (`OpX2aVeX4X2b`, `OpX2TbTaC`, `OpX2TaC`).
- `ia64_opcodes_a[]` enumerates arithmetic, compare, packed-SIMD, and immediate forms.
- `A` and `A2` set type/output-count pairs; `A2` rows mainly model dual-predicate compare instructions.
- Many rows are explicit pseudos using operand swapping or alternate names, especially `cmp*` families and `mov` aliases for `adds`/`addl`.

Dependencies:
- `ia64-opc.h` for `struct ia64_opcode`, operand IDs, flag macros like `PSEUDO`.

Integration role:
- Feeds `ia64-gen` as the canonical editable description of A-type encodings and aliases.

Risks:
- Compare families are highly repetitive; pseudo/non-pseudo distinctions depend on operand ordering and flags rather than separate decoder logic.
- Macro-generated masks obscure exact bit layouts during review.
- Comment notes that one `mov` immediate pseudo was deliberately removed because relocatable immediates broke it.

Study notes:
- Rows sharing the same encoding but different operand ordering are how assembler-friendly pseudo mnemonics are represented.
- Packed ops (`padd*`, `psub*`, `pcmp*`) encode suffix semantics directly in mnemonic names before generator compaction.
