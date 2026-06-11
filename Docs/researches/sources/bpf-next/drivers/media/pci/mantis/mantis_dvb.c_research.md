# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_dvb.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_dvb.c`
- **Purpose/integration:** Sets up the Linux DVB adapter/demux/dmxdev/frontend stack and couples streaming to bridge DMA. `mantis_dvb_start_feed()` starts DMA on first feed; `mantis_dvb_stop_feed()` stops it on last feed; `mantis_frontend_power()` and `mantis_frontend_soft_reset()` abstract per-board GPIO power/reset control.
- **Risks/study notes:** Frontend attach is delegated to `hwconfig->frontend_init`, so board files are critical. Feed counting is a plain increment/decrement on `mantis->feeds`; correctness relies on DVB core serialization. `disable_work_sync()` is used immediately after `INIT_WORK()`, so study expected workqueue semantics for this pattern if behavior seems odd.
