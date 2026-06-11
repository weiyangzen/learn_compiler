# Research: sources/bpf-next/drivers/media/pci/ttpci/budget-core.c

Source group: `group-002176-c2606fb14a47`
Grouped report: `Docs/researches/groups/group-002176-c2606fb14a47_research.md`

## `sources/bpf-next/drivers/media/pci/ttpci/budget-core.c`
- Purpose: common SAA7146-based “budget” DVB core for DMA TS capture, DVB demux/net registration, I2C setup, DEBI bus access, and shared init/deinit hooks used by card-specific drivers.
- Important symbols/config: TS buffer geometry macros (`TS_WIDTH*`, `TS_HEIGHT_MASK*`, `TS_*BUFSIZE*`), module params `debug` and `bufsize`, capture control (`start_ts_capture`, `stop_ts_capture`), IRQ bottom half `vpeirq`, DEBI helpers `ttpci_budget_debiread/_debiwrite`, lifecycle entry points `ttpci_budget_init`, `ttpci_budget_deinit`, `ttpci_budget_init_hooks`.
- Dependencies: SAA7146 register helpers/macros, DVB core (`dvb_dmx_*`, `dvb_register_adapter`, `dvb_net_init`), I2C core, EEPROM MAC parsing, DMA sync APIs, workqueues, and `struct budget` from `budget.h`.
- Integration role: initializes the shared adapter state, allocates DMA backing (`grabbing` + page table), wires demux feed callbacks to TS capture, hooks frontend `read_status` so TS DMA starts only on lock, and exports symbols for sibling ttpci modules.
- Risks: `dma_buffer_size` is a global module parameter shared across boards; `budget_stop_feed` decrements `feeding` without visible underflow guard; frontend hook rewrites `dvb_frontend->ops.read_status` in place; warning logic in `vpeirq` is heuristic and only reports after repeated >80% usage.
- Study notes: the capture path is “frontend lock -> `budget_read_fe_status` -> start/stop DMA -> IRQ10 queues `vpeirq` -> `dvb_dmx_swfilter_packets`”. Card type and `video_port` drive different SAA7146 routing/register programming.
