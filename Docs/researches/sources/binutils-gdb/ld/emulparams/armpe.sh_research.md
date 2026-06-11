# Research: sources/binutils-gdb/ld/emulparams/armpe.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armpe.sh`
Purpose: ARM PE/COFF configuration. Key config: `OUTPUT_FORMAT="pei-arm-little"`, relocatable `pe-arm-little`, PE template, underscore symbol prefix, page size. Dependencies/integration: Windows-style ARM target, distinct from WinCE variant. Risks/study: no auto-import flag here, unlike some PE configs.
