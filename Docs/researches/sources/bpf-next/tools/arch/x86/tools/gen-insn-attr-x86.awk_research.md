# Research: sources/bpf-next/tools/arch/x86/tools/gen-insn-attr-x86.awk

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/tools/gen-insn-attr-x86.awk`
- Large build-time parser/generator that transforms `x86-opcode-map.txt` into `inat-tables.c`. It maintains state for escape/group/AVX/XOP tables, converts operand mnemonics into attribute flags, tracks prefix variants, and emits either normal const tables or boot-compressed initialization code.
- Depends on very specific opcode-map syntax and on `inat.h`’s flag/prefix/group model. Important internals are `convert_operands()`, the regex sets for immediates/prefixes/VEX/EVEX/XOP, table printers, and the global array emitters in `END`.
- Risks/study notes: highly regex-driven and intentionally strict, so small format drift in the opcode map can break generation. To understand decoder behavior, study this together with `inat.h` and `lib/inat.c`; this script is where most of the semantic encoding is actually defined.
