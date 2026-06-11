# Research: sources/binutils-gdb/ld/emulparams/nds32belf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/nds32belf.sh`
Purpose: Big-endian NDS32 wrapper. Key config: sources `nds32elf.sh`, sets `OUTPUT_FORMAT="$BIG_OUTPUT_FORMAT"`. Dependencies/integration: endian-only specialization. Risks/study: base file also sets `COMPILE_IN=no`, which is inherited.
