# Research: sources/binutils-gdb/ld/emulparams/arm_wince_pe.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/arm_wince_pe.sh`
Purpose: Windows CE PE parameters for ARM. Key config: PE script/template, WinCE-specific `OUTPUT_FORMAT`, relocatable format, no underscore prefix, page size, default subsystem. Dependencies/integration: PE backend with ARM/WinCE ABI naming. Risks/study: distinct from generic `armpe.sh`; output-format strings encode WinCE differences.
