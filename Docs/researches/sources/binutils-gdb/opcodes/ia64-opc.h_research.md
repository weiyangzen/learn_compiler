# Research: sources/binutils-gdb/opcodes/ia64-opc.h

Source group: `group-000552-1ce4feaf70bd`
Grouped report: `Docs/researches/groups/group-000552-1ce4feaf70bd_research.md`

## `sources/binutils-gdb/opcodes/ia64-opc.h`
- Purpose: local convenience header for IA-64 opcode-table source files.
- Important symbols/config:
  - Defines core opcode bit helpers `bOp`, `mOp`, `Op`.
  - Re-exports opcode flag names as short aliases: `FIRST`, `PRIV`, `PSEUDO`, `POSTINC`, etc.
  - Re-exports a large set of operand enum aliases (`R1`, `F2`, `MR3`, `AR_CSD`, `IMMU64`, `TGT64`, `CNT6a`, `STRD5b`, ...).
- Dependencies:
  - Includes `opcode/ia64.h`, which must provide `ia64_insn`, operand enums, opcode flags, and struct definitions.
- Integration role:
  - Keeps the large table files readable by replacing verbose enum constants with short symbolic names.
  - Standardizes how opcode table sources describe operands and flags.
- Risks:
  - Pure macro aliasing means no type safety; name collisions or stale aliases would compile cleanly but misencode data.
  - Readers need the upstream enum definitions to know actual operand semantics.
- Study notes:
  - This is a glossary for the IA-64 table sources.
  - Start here before reading the table files so the operand/flag abbreviations are legible.
