# Research: sources/bpf-next/drivers/media/pci/saa7134/saa7134-dvb.c

Source group: `group-002172-c2650d4de884`
Grouped report: `Docs/researches/groups/group-002172-c2650d4de884_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-dvb.c`
- Purpose: board-specific DVB/ATSC/SAT frontend glue for the TS engine; mostly attachment/configuration of demods, tuners, LNB power chips, and firmware callbacks.
- Important symbols/config: global `antenna_pwr`, `use_frontend`, many static config structs (`mt352_config`, `tda1004x_config`, `tda18271_config`, etc.), helper wrappers for tuner init/sleep/gate control, and `dvb_init()`/`dvb_fini()` as the backend entry points.
- Dependencies: `vb2_dvb`, `saa7134_ts_qops`, the core I2C adapter, many external frontend/tuner drivers, firmware loading via `request_firmware`, and board-specific GPIO helpers like `saa7134_set_gpio()`.
- Integration role: registers as `SAA7134_MPEG_DVB` through `saa7134_ts_register()`; when core detects a board whose `mpeg` type matches, `dvb_init()` allocates one frontend, initializes the TS vb2 queue, runs a large board switch to attach the right frontend chain, then registers the DVB bus.
- Risks: the giant board switch is fragile and policy-heavy; hybrid boards depend on `use_frontend` global state; several paths override frontend ops (`sleep`, `set_voltage`, `i2c_gate_ctrl`) and stash originals in `dev`, so ordering matters; attach failures often collapse to generic `-EINVAL`.
- Study notes: read `configure_tda827x_fe()` once, then skim `dvb_init()` by board family: MT352/TDA1004x terrestrial, TDA10086 satellite, NXT200x/LGDT/S5H/MB86A ATSC/ISDB-like variants; `attach_xc3028` is a late tuner-attach special case.
