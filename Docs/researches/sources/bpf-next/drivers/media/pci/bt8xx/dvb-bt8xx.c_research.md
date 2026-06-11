# Research: sources/bpf-next/drivers/media/pci/bt8xx/dvb-bt8xx.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/dvb-bt8xx.c`
- Purpose: Bt8xx-based DVB bridge driver tying the `bt878` DMA engine to Linux DVB demux/frontend infrastructure for several board variants.
- Important symbols: `dvb_bt8xx_work()` feeds captured TS blocks into `dvb_dmx_swfilter[_204]`; `dvb_bt8xx_start_feed()`/`stop_feed()` refcount active demux feeds and start/stop DMA; `frontend_init()` selects per-board demod/tuner attach/config paths; `dvb_bt8xx_probe()` sets GPIO/DMA mode per board and binds the matching `bt878`.
- Dependencies: Linux DVB core (`dvb_register_adapter`, `dvb_dmx_init`, `dvb_net_init`), `bttv` GPIO helpers, `bt878` global device list, many frontend drivers (`mt352`, `zl10353`, `sp887x`, `dst`, `cx24110`, `or51211`, `lgdt330x`, `simple_tuner`).
- Integration role: Core runtime for legacy PCI TV/DVB cards; this file owns probing, frontend attach, demux setup, TS handoff, and teardown.
- Risks: board-specific magic GPIO values and PLL/tuner tables are hardware-fragile; `dvb_bt8xx_878_match()` ignores `bttv_nr` and depends on PCI slot equality/global arrays; many `i2c_transfer`/`mt352_write` calls ignore return values; unload path frees `card` but not DST `state` explicitly after attach.
- Study notes: The switch in `frontend_init()` is the board support matrix; `dvb_bt8xx_load_card()` shows the standard DVB demux frontend topology; tuner helpers encode vendor-specific frequency-to-register logic.
