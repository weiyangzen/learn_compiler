# Research: sources/binutils-gdb/gdbsupport/ax.def

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/ax.def`
- Purpose: authoritative opcode table for agent-expression bytecode.
- Important symbols: `DEFOP` entries with fixed names, stack effects, argument sizes, data sizes, and explicit opcode values.
- Dependencies: consumed by macro expansion elsewhere; no standalone code here.
- Integration role: this is ABI/protocol data. Numeric opcode stability matters because independent agent bytecode engines may not be recompiled in lockstep.
- Risks/study notes: comments explicitly warn that opcode values should remain fixed; even “placeholder” entries like `invalid2` are layout-significant.
