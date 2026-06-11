# Research: sources/binutils-gdb/ld/emulparams/arclinux_nps.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/arclinux_nps.sh`
Purpose: Linux ARC NPS specialization. Key config: sources `arclinux.sh` then `arc-nps.sh` to append NPS memory overlays/symbols. Dependencies/integration: composition-based specialization rather than standalone settings. Risks/study: the order matters because `arc-nps.sh` prepends/appends `OTHER_SECTIONS`.
