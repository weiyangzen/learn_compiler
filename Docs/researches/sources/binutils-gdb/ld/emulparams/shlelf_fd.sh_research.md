# Research: sources/binutils-gdb/ld/emulparams/shlelf_fd.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/shlelf_fd.sh`
Purpose: SH FDPIC ELF configuration. Key config: sources `shlelf_linux.sh`, switches output to `elf32-sh-fdpic`, custom GOT with function descriptors, `.rela.got.funcdesc`, and `.rofixup` begin/end symbols. Dependencies/integration: FDPIC ABI overlay on SH Linux base. Risks/study: comment warns sibling sourcing; GOT semantics materially differ.
