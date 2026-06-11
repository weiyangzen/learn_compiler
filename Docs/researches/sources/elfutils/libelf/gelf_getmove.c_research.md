# Research: sources/elfutils/libelf/gelf_getmove.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_getmove.c`
Generic accessor for `ELF_T_MOVE` records. It validates the data type, locks the ELF, widens 32-bit `Elf32_Move` fields manually (with `m_info` copied directly because 32/64 `M_*` packing semantics match), or copies `Elf64_Move` directly. Study note: this is another example where GElf carries widened fields but still preserves architecture-specific bit packing in `m_info`.
