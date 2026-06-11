# Research: sources/binutils-gdb/ld/emulparams/d30velf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/d30velf.sh`
Purpose: D30V larger-capacity generic configuration. Key config: same template and address model as above, but `TEXT_SIZE`/`DATA_SIZE` are `2000K`. Dependencies/integration: another board memory profile. Risks/study: size-only changes still alter overflow and placement behavior significantly.
