# Research: sources/elfutils/libelf/elf_update.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf_update.c`
- Purpose: top-level update API that recomputes layout and optionally writes the resulting ELF image back to the file.
- Important symbols: `elf_update`, internal `write_file`; validates command, computes section count, calls `__elf32/64_updatenull_wrlock`, and then dispatches to `__elf32/64_updatemmap` or `__elf32/64_updatefile`.
- Dependencies/integration: coordinates file resizing (`ftruncate`), optional mmap setup, `posix_fallocate`, permission-bit restoration (`fchmod`), and dirty/readonly/fd-disabled checks.
- Risks/study notes: this is the bridge between in-memory mutation APIs and durable output; write behavior differs significantly for mmap vs `pwrite`, and parent archive members are explicitly excluded from standalone file resizing.
