# Research: sources/binutils-gdb/opcodes/ia64-asmtab.h

Source group: `group-000551-ed87c7765c39`
Grouped report: `Docs/researches/groups/group-000551-ed87c7765c39_research.md`

## `sources/binutils-gdb/opcodes/ia64-asmtab.h`
Purpose: declares the compact table formats consumed by IA-64 opcode lookup/assembly/disassembly code after `ia64-gen` shrinks the source opcode tables.

Important symbols/configuration:
- `struct ia64_main_table`: compact base opcode record: string-table index, opcode type, outputs, base bits/mask, up to 5 operand IDs, flags, and root completer index.
- `struct ia64_completer_table`: DAG node for mnemonic suffixes/completers, including bit patch (`bits`, `mask`, `offset`), alternate/subentry links, terminal marker, and dependency index.
- `struct ia64_dis_names`: reverse-mapping entry for disassembly; `completer_index` is a bit-encoded walk through the completer DAG, `insn_index` selects `main_table`, `next_flag` chains alternate decodes, `priority` orders them.

Dependencies:
- `opcode/ia64.h` for `ia64_insn` and opcode/operand enum compatibility.

Integration role:
- This is the schema contract between generated tables and consumers. Comments document the core rule that only terminal completers contribute dependencies, which matters for hazard/resource analysis.

Risks:
- Bitfields (`offset`, `terminal_completer`, `insn_index`, `next_flag`) rely on compiler C layout within the build, so the tables are source-level ABI, not a portable serialized format.
- `operands[5]` hard-codes operand-count limits.

Study notes:
- The completer DAG is central: one base opcode plus suffix paths like `cmp.lt.unc`.
- `completer_index` in `ia64_dis_names` is not a flat ID; it is a traversal encoding.
