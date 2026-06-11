# Research: sources/bpf-next/tools/objtool/arch/loongarch/special.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/loongarch/special.c`
- Purpose: LoongArch-specific discovery of switch/jump tables and fallback handling for alternatives/cpu-feature naming.
- Important symbols: `arch_find_switch_table()`, `find_reloc_by_table_annotate()`, `get_rodata_table_size_by_table_annotate()`, `find_reloc_of_rodata_c_jump_table()`.
- Dependencies: Generic special-section helpers, ELF reloc iteration, list utilities, and the `.rela.discard.tablejump_annotate` convention.
- Integration role: Feeds jump-table relocation heads back into generic `check.c` so dynamic jumps can be expanded into CFG alternatives.
- Risks: `arch_support_alt_relocation()` is always false, so PC-relative relocations inside alternatives are unsupported. Table-size discovery mutates and walks a temporary linked list in a fairly fragile way; malformed annotations can degrade to `table_size = 0`.
- Study notes: There are two discovery paths: explicit tablejump annotations and `.rodata` relocations targeting `C_JUMP_TABLE_SECTION`.
