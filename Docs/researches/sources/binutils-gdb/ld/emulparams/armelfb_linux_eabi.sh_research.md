# Research: sources/binutils-gdb/ld/emulparams/armelfb_linux_eabi.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armelfb_linux_eabi.sh`
Purpose: Big-endian Linux ARM EABI wrapper. Key config: sources `armelf_linux_eabi.sh`, overrides default output to big-endian. Dependencies/integration: endian plus EABI exception-table behavior. Risks/study: thin wrapper over an ABI-critical base.
