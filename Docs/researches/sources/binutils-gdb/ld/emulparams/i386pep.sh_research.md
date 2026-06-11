# Research: sources/binutils-gdb/ld/emulparams/i386pep.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/i386pep.sh`
Purpose: PE+ x86-64 configuration. Key config: `ARCH="i386:x86-64"`, `SCRIPT_NAME=pep`, `OUTPUT_FORMAT="pei-x86-64"`, relocatable `pe-x86-64`, underscore prefix, auto-import. Dependencies/integration: 64-bit Windows PE target. Risks/study: PE+ uses `pep` template, not `pe`.
