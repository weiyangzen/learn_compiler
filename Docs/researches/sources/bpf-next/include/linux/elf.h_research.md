# Research: sources/bpf-next/include/linux/elf.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/elf.h`
Generic kernel ELF glue header. It pulls in arch and UAPI ELF definitions, supplies default personality/start-thread/additional-pages macros, selects 32- vs 64-bit aliases (`elfhdr`, `elf_phdr`, `Elf_Word`, etc.), defines internal `struct gnu_property`, and gates arch extensions like `arch_parse_elf_property()` and `arch_elf_adjust_prot()` behind config flags. Integration point is everything around `binfmt_elf`, ELF core dumping, and GNU property parsing. Dependencies are intentionally layered: arch headers override weak defaults, and optional extra note/protection hooks are stubbed out if unsupported. Risk comes from silent defaulting: if an architecture forgets to override a needed hook, behavior falls back to permissive/no-op semantics.
