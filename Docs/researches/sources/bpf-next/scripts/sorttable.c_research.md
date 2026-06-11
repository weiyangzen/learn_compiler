# Research: sources/bpf-next/scripts/sorttable.c

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/sorttable.c`
- Purpose: mutates ELF kernel images in place to sort exception tables, and conditionally ORC unwind tables and `__mcount_loc` data, so runtime lookup code can assume sorted metadata.
- Important symbols: `do_file()` chooses machine-specific sort strategy; `do_sort()` locates ELF sections/symbols and clears `main_extable_sort_needed`; `sort_relative_table*()` normalize relative offsets before `qsort`; optional thread workers `sort_orctable()` and `sort_mcount_loc()`.
- Dependencies/integration: depends on `elf-parse.h`, ELF section/symbol layout, architecture `e_machine`, and compile-time feature flags `UNWINDER_ORC_ENABLED` / `MCOUNT_SORT_ENABLED`. Consumes optional `nm -S` symbol listings via `-s`.
- Risks/study notes: this is ABI-sensitive binary rewriting. Mistakes in relocation type assumptions, section discovery, or architecture handling corrupt `vmlinux`. Concurrency is limited to worker threads over shared globals, so thread setup and global initialization ordering matter.
