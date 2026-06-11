# Research: sources/binutils-gdb/ld/emulparams/elf32rx_linux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32rx_linux.sh`
Purpose: RX Linux ELF configuration. Key config: Linux output format, `ENTRY=start`, `EXTRA_EM_FILE=rxlinux`, stack symbol/sentinel, otherwise similar top-level layout to embedded RX. Dependencies/integration: Linux-specific backend/emulation path. Risks/study: still marks `EMBEDDED=yes`, so template assumptions may remain partly embedded-style.
