# Research: sources/binutils-gdb/ld/emulparams/arcv2elf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/arcv2elf.sh`
Purpose: ARCv2 embedded memory-layout configuration with fixed ICCM/DCCM memories. Key config: endianness-based output, memory-region variables (`ICCM_SIZE`, `RAM_*`, `STARTUP_MEMORY`, etc.), `GENERIC_BOARD=no`, JLI/sdata support, embedded ELF baseline. Dependencies/integration: intended for generic script templates that understand named memory regions. Risks/study: memory symbols are part of script generation, not just documentation.
