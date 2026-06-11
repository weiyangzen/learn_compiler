# Research: sources/binutils-gdb/ld/emulparams/elf32tilegx.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32tilegx.sh`
Purpose: 32-bit TILE-Gx ELF configuration. Key config: shared/PIE/combreloc, 64-byte alignment, `SEPARATE_GOTPLT=8`, `LIBPATH_SUFFIX=32`, and fixed interrupt vector sections at high addresses. Dependencies/integration: userland/shared-capable TILE architecture target. Risks/study: hard-coded interrupt vectors are ABI-specific.
