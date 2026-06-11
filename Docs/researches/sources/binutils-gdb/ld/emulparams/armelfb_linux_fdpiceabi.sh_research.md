# Research: sources/binutils-gdb/ld/emulparams/armelfb_linux_fdpiceabi.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armelfb_linux_fdpiceabi.sh`
Purpose: Big-endian Linux ARM FDPIC EABI wrapper. Key config: sources FDPIC EABI config and sets big-endian FDPIC output. Dependencies/integration: endian specialization of FDPIC ARM. Risks/study: only output format changes here, but loader ABI is inherited from FDPIC base.
