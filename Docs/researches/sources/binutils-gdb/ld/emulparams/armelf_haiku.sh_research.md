# Research: sources/binutils-gdb/ld/emulparams/armelf_haiku.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armelf_haiku.sh`
Purpose: Haiku ARM configuration. Key config: userland page sizes, `__data_start`, ARM glue sections, ABI-compliant exception sections, `TARGET2_TYPE=got-rel`, `NO_SMALL_DATA`, and Haiku interpreter via `elf_haiku.sh`. Dependencies/integration: standalone userland-style ARM config rather than a tiny wrapper. Risks/study: note the explicit hidden exidx start/end symbol placement differs slightly from other ARM variants.
