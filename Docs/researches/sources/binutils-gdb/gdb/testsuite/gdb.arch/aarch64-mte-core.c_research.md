# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-mte-core.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-mte-core.c`
Purpose: populates multiple `PROT_MTE` mappings with allocation tags and then crashes for corefile inspection. Important symbols: `HWCAP2_MTE`, `PROT_MTE`, `PR_SET_TAGGED_ADDR_CTRL` constants, `NMAPS`, `mmap_pointers`, `set_tag`, `set_logical_tag`, `fill_map_with_tags`, and `main`; dependencies are Linux AArch64 MTE auxv/prctl/mmap/mprotect ABI and MTE instructions (`stg`). Integration/risk/study: this is a strong fixture for corefile memory-tag capture across multiple VMAs; risks are kernel/MTE availability and deliberate crash semantics.
