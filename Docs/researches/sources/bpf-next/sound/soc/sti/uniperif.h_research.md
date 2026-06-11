# Research: sources/bpf-next/sound/soc/sti/uniperif.h

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/sti/uniperif.h`
- Purpose: large shared register/macro header and common type definition file for STI uniperipheral player/reader code. It defines version-sensitive register accessors, hardware capabilities, runtime state enums, and the central `struct uniperif`.
- Dependencies/integration: all STI uniperipheral source files depend on these macros for MMIO programming and on the shared structs for DAI/DMA/runtime state.
- Risks/study notes: many macros encode unsupported fields as shift `-1` or mask `0`, so callers must gate usage by IP version; the file has duplicated macro names (`UNIPERIF_CHANNEL_STA_REGN`, `UNIPERIF_I2S_FMT_PADDING_MASK`), which is easy to miss during maintenance; helpers are mostly raw read/modify/write macros with no locking semantics.
