# Research: sources/elfutils/libelf/gelf_getphdr.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_getphdr.c`
Reads a program header entry into `GElf_Phdr`. It validates `elf`, `kind`, and `dst`, acquires the read lock, lazily materializes the class-specific phdr array if absent, checks `ndx` against `__elf_getphdrnum_chk_rdlock`, then widens 32-bit fields or memcpy-copies 64-bit entries. Integration role is generic access to program headers with lazy internal parsing; note the lock drop/reacquire around backend materialization.
