# Research: sources/binutils-gdb/ld/emulparams/arc-endianness.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/arc-endianness.sh`
Purpose: Helper fragment choosing ARC endianness from `$target`. Key config: sets `ARC_ENDIAN` to `big` for `arceb-*`, otherwise `little`. Dependencies/integration: sourced by ARC emulation parameter files before selecting output formats. Risks/study: wildcard default means “all targets” builds fall back to little-endian.
