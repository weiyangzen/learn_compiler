# Research: sources/binutils-gdb/ld/emulparams/pdp11.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/pdp11.sh`
Purpose: PDP-11 a.out configuration. Key config: script `pdp11`, page size `8192`, `EXTRA_EM_FILE=pdp11`, `DATA_SEG_ADDR` depends on `LD_FLAG` containing `textonly`. Dependencies/integration: classic PDP-11 target. Risks/study: `LD_FLAG` substring matching controls data placement.
