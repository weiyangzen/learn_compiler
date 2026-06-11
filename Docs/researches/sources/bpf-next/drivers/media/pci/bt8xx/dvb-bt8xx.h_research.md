# Research: sources/bpf-next/drivers/media/pci/bt8xx/dvb-bt8xx.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/dvb-bt8xx.h`
- Purpose: local data model and frontend include hub for the Bt8xx DVB driver.
- Important symbols: `struct dvb_bt8xx_card` holds synchronization (`lock`), feed count, DVB adapter/demux/dmxdev/frontend state, GPIO/DMA mode values, I2C adapter, and attached DVB frontend.
- Dependencies: pulls in `bttv.h`, `dvbdev.h`, `dvb_net.h`, and all frontend config headers used by `dvb-bt8xx.c`.
- Integration role: shared contract between probe/runtime code and frontend/tuner callbacks, especially via `fe->dvb->priv`.
- Risks: header is tightly coupled to many frontend headers, so build dependencies are broad; no ownership comments for `bt`/`fe`.
- Study notes: `gpio_mode`, `op_sync_orin`, and `irq_err_ignore` are the per-board hardware knobs passed into `bt878_start()`.
