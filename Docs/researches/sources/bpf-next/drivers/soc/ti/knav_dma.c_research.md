# Research: sources/bpf-next/drivers/soc/ti/knav_dma.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/knav_dma.c`
- Purpose: Keystone Navigator packet DMA driver managing DMA instances, TX channels, RX flows, DT discovery, runtime PM, and a small public open/close API.
- Important symbols: `struct knav_dma_device`, `struct knav_dma_chan`, `knav_dma_open_channel()`, `knav_dma_close_channel()`, `chan_start()`, `chan_stop()`, `knav_dma_hw_init()`, `dma_init()`.
- Dependencies/integration: tied to DT properties like `ti,navigator-dmas`, `ti,navigator-dma-names`, per-instance register resources, runtime PM, debugfs, and the public header `linux/soc/ti/knav_dma.h`.
- Risks: global singleton `kdev` makes the subsystem effectively single-instance; open/close rely on atomics and shared structs with little higher-level serialization; teardown spins on hardware state with a short timeout and no recovery path beyond error logging.
- Study notes: RX is modeled around flows while TX is modeled around channels; `enable-all` pre-initializes hardware for DSP/userspace use cases instead of on-demand channel start.
