# Research: sources/binutils-gdb/ld/emulparams/avrxmega2.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/avrxmega2.sh`
Purpose: AVR XMEGA2 parameters. Key config: same base map as XMEGA1 plus `MAYBE_FLMAP=1`, signaling optional flash mapping support. Dependencies/integration: shared with `_flmap` derivative. Risks/study: `MAYBE_FLMAP` suggests later script logic can branch on this flag.
