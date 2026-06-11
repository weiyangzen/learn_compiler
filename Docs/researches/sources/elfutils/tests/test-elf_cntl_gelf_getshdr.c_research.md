# Research: sources/elfutils/tests/test-elf_cntl_gelf_getshdr.c

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/test-elf_cntl_gelf_getshdr.c`
Purpose: validates that `gelf_getshdr` keeps working after different read modes and after `elf_cntl(ELF_C_FDREAD)` with the fd closed. Important configuration is the first CLI argument choosing `READ`, `MMAP`, or `FDREAD`; the loop prints each section’s `sh_offset`. Integration role is regression coverage for lazy-read/fd-decoupling semantics in libelf; risk is that it dereferences `shdr` without a null check after `gelf_getshdr`.
