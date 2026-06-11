# Research: sources/binutils-gdb/ld/emulparams/elf64hppa.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64hppa.sh`
Purpose: 64-bit HPPA ELF configuration. Key config: fixed HP-UX-like text/data/shared addresses, custom `LIB_PATH`, `ENTRY="main"`, many PA-RISC-specific sections (`.PARISC.*`, `.opd`, `.dlt`, special init/fini/preinit arrays), huge bss sections, TLS placeholder symbols, and reloc sections for `.dlt`/`.opd`. Dependencies/integration: rich HPPA64 script logic with `EXTRA_EM_FILE=hppa64elf`. Risks/study: this file encodes many HP-specific ABI quirks; `.dlt` replaces normal GOT terminology.
