# Research: sources/elfutils/tests/arextract.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/arextract.c`
- Purpose: extracts a named archive member to an output file and verifies each sub-`Elf` has distinct `Elf_Arhdr` storage.
- Important symbols: global `hdr_list` records `(subelf, arhdr)` pairs; extraction uses `elf_getbase(subelf)` plus `pread`/`write`; post-extraction validation checks `ar_name`/`ar_rawname` uniqueness across cached headers.
- Dependencies: `libelf`, raw FD I/O, `system.h`.
- Integration role: tests archive random access and a subtle lifetime/aliasing property of per-member `Elf_Arhdr` objects.
- Risks: leaks/cleanup are only handled on the success path; once the named member is found it exits immediately after verification; uses archive member size from header directly.
- Study notes: the most interesting assertion is not extraction itself, but that libelf returns per-member header objects instead of a shared mutable buffer.
