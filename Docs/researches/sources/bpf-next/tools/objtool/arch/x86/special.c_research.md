# Research: sources/bpf-next/tools/objtool/arch/x86/special.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/x86/special.c`
- Purpose: x86-specific alternative normalization, jump-table recognition, and CPU-feature naming for disassembly.
- Important symbols: `arch_handle_alternative()`, `arch_find_switch_table()`, `arch_support_alt_relocation()`, `arch_cpu_feature_name()`.
- Dependencies: `cpu-feature-names.c`, `asm/cpufeatures.h`, reloc lookup helpers, and `file->ignore_unreachables`.
- Integration role: Supplies robust jump-table detection for indirect jumps and gives disassembly readable alternative feature labels.
- Risks: RIP-relative jump tables trigger global `ignore_unreachables`, intentionally suppressing later warnings across the whole object. This is pragmatic but coarse.
- Study notes: The code documents three x86 switch-table patterns and explicitly supports C jump tables placed in `C_JUMP_TABLE_SECTION`.
