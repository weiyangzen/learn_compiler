# Research: sources/bpf-next/drivers/media/pci/saa7164/saa7164-dvb.c

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-dvb.c`
- Purpose: DVB transport-side support for SAA7164 boards, including frontend attachment, demux/net registration, and TS DMA stream state transitions.
- Important symbols/configuration:
  - Board-specific demod/tuner configs for `tda10048`, `tda18271`, `s5h1411`, `lgdt3306a`, `si2168`, `si2157`.
  - `si2157_attach()` dynamically instantiates an I2C client and pins the tuner module with `try_module_get()`.
  - Port state helpers mirror firmware DMA states: `saa7164_dvb_stop_port()`, `..._acquire_port()`, `..._pause_port()`, `..._start_port()`.
  - Feed reference counting is via `dvb->feeding` in `saa7164_dvb_start_feed()` / `saa7164_dvb_stop_feed()`.
  - `dvb_register()` allocates DMA buffers, registers adapter/frontend/demux/dmxdev/frontends/net.
- Dependencies:
  - DVB core, demux, dmxdev, frontend attach helpers, I2C device creation.
  - Firmware API transition/control functions and buffer allocator from the SAA7164 core.
- Integration role:
  - Bridges firmware-managed TS DMA into the Linux DVB stack; actual packet delivery comes from `saa7164_core.c` calling `dvb_dmx_swfilter_packets()` on TS IRQs.
  - Board switch in `saa7164_dvb_register()` is the hardware topology map from board ID to concrete frontend+tuner chain.
- Risks:
  - `saa7164_dvb_acquire_port()` treats `SAA_ERR_ALREADY_STOPPED` as acceptable for acquire, which may reflect odd firmware semantics or a lax check.
  - DMA buffers allocated before `dvb_register_adapter()` are not explicitly freed on registration failure here; cleanup relies on later unregister or probe unwind outside this function.
  - Several I2C attach paths do not propagate detailed error causes; failures collapse to `-1`/`-ENODEV`.
- Study notes:
  - Compare each board case against `saa7164_board` definitions to verify bus selection and port numbering.
  - Trace `saa7164_buffer_cfg_port()` to see how DVB DMA buffers are exposed to firmware.
