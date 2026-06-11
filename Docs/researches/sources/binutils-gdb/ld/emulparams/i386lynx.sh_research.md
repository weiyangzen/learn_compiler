# Research: sources/binutils-gdb/ld/emulparams/i386lynx.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/i386lynx.sh`
Purpose: LynxOS i386 ELF configuration. Key config: entry `_main`, static vs dynamic text base selection using `_DYNAMIC`, page size, shared-script generation, interpreter `/usr/lib/ld.so.1`, and unsets `EMBEDDED` to leave room for headers. Dependencies/integration: userland ELF with Lynx-specific entry/layout. Risks/study: `TEXT_START_ADDR` is expression-based and depends on whether `_DYNAMIC` is defined.
