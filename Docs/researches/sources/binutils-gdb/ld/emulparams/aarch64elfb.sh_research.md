# Research: sources/binutils-gdb/ld/emulparams/aarch64elfb.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64elfb.sh`
Purpose: Big-endian LP64 wrapper. Key config: sources `aarch64elf.sh` and overrides `OUTPUT_FORMAT` to `elf64-bigaarch64`. Dependencies/integration: thin endian variant of the base AArch64 ELF emulation. Risks/study: same caveat as other wrappers: only explicit overrides differ.
