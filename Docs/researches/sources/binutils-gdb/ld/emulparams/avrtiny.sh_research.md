# Research: sources/binutils-gdb/ld/emulparams/avrtiny.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/avrtiny.sh`
Purpose: AVR tiny-family parameters. Key config: `ARCH=avr:100`, tiny flash/data sizes, `DATA_ORIGIN=0x0800040`, `RODATA_PM_OFFSET=0x4000`, config-region naming (`FUSE_NAME=config`) and small fuse/lock/signature sizes. Dependencies/integration: specialized tiny-family map over common AVR backend. Risks/study: `FUSE_NAME` differs from normal `fuse`, and program-memory rodata offset is unique.
