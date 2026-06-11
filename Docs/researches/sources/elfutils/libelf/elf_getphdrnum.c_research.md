# Research: sources/elfutils/libelf/elf_getphdrnum.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf_getphdrnum.c`
- Purpose: reports program-header count, including extended `PN_XNUM` handling and light truncation checks.
- Important symbols: `__elf_getphdrnum_rdlock`, `__elf_getphdrnum_chk_rdlock`, `elf_getphdrnum`; when `e_phnum == PN_XNUM`, section 0 `sh_info` is consulted.
- Dependencies/integration: depends on loaded ELF headers and possibly section-header accessors; `chk_rdlock` also validates `e_phoff`/file size if phdrs are not yet loaded.
- Risks/study notes: caller-visible count may be reduced if the file is truncated; missing ELF headers produce `ELF_E_WRONG_ORDER_EHDR`.
