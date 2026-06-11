# Research: sources/bpf-next/sound/soc/sprd/sprd-mcdt.h

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/sprd/sprd-mcdt.h`
- Purpose: public client header for MCDT users. It defines channel kinds, DMA channel enums, callback ABI, and `struct sprd_mcdt_chan`, which carries controller backpointer, FIFO physical address, mode flags, and list linkage.
- Dependencies/integration: consumers compile against this header and call `sprd_mcdt_request_chan()`, FIFO read/write helpers, and interrupt/DMA mode switches. The `CONFIG_SND_SOC_SPRD_MCDT` guard provides real prototypes or stub fallbacks.
- Risks/study notes: this is ABI-like surface for in-tree clients, so field layout matters; the stubbed-off implementation returns `NULL`/`-EINVAL`/`0`, which callers must handle correctly; `dma_chan` exists in the struct but the implementation shown does not persist the chosen channel.
