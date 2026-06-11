# Research: sources/binutils-gdb/ld/emulparams/hppa64linux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/hppa64linux.sh`
Purpose: HPPA64 Linux ELF configuration. Key config: 64-bit Linux output, page sizes, conditional `DATA_SEGMENT_*` behavior for `-N`, `DATA_SECTION_ALIGNMENT`, `.PARISC.unwind`, `.opd/.plt/.dlt`, `.hbss`, TLS placeholder symbols, `.rela.dlt/.rela.opd`, and text-dynamic placement. Dependencies/integration: Linux-specific counterpart to generic HPPA64 ELF. Risks/study: `LD_FLAG=N` materially alters segment-alignment logic.
