# Research: sources/binutils-gdb/ld/emulparams/armelf_linux_eabi.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armelf_linux_eabi.sh`
Purpose: Linux ARM EABI refinement. Key config: sources `armelf_linux.sh` and adds ABI-compliant `.ARM.extab/.ARM.exidx` sections with `__exidx_start/end`. Dependencies/integration: minimal but ABI-critical overlay on Linux ARM. Risks/study: exception table layout is the main distinction between older ARM and EABI modes.
