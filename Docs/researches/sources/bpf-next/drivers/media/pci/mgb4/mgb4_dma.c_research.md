# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_dma.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_dma.c`
- **Purpose/integration:** Generic DMAEngine wrapper on top of AMD XDMA channels. `mgb4_dma_transfer()` configures a channel, prepares an SG transfer, waits for completion, and terminates on timeout; `mgb4_dma_channel_init/free()` request and release named `c2h*`/`h2c*` channels.
- **Risks/study notes:** Completion objects are initialized once in channel init but not visibly reinitialized per transfer, so repeated transfers deserve scrutiny. Timeouts are hard-coded to 10 seconds. Channel naming must match the slave-map names created in `mgb4_core.c`.
