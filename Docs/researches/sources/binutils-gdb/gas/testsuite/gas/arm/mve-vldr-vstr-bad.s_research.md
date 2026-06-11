# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vldr-vstr-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vldr-vstr-bad.s`
Tiny negative file that intentionally omits brackets and addressing syntax for `vldrb/vldrh/vldrw/vstrb/vstrh/vstrw`. Its job is parser-hardening: prevent register forms from being accepted as if they were addressing modes.
