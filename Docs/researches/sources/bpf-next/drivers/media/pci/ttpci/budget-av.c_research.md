# Research: sources/bpf-next/drivers/media/pci/ttpci/budget-av.c

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/ttpci/budget-av.c`
- Purpose: driver for SAA7146-based “budget” DVB cards with analog video input and optionally CI support.
- Important symbols/config:
  - `struct budget_av` extends `struct budget` with analog-video state, CI state, and per-board frontend quirks.
  - CI support is implemented through DEBI transactions plus four GPIO lines; `ciintf_*` functions provide the `dvb_ca_en50221` hooks.
  - `saa7113_init()` / `saa7113_setinput()` configure the analog decoder and expose two V4L2 inputs (`Composite`, `S-Video`).
  - Large blocks of frontend/tuner config (`stv0299`, `tda1002x`, `tda1004x`, `stb0899`, `tda8261`, `tua6100`, etc.) are selected in `frontend_init()` by PCI subsystem ID.
  - `budget_av_attach()` initializes budget core, analog capture, MAC EEPROM readout, DVB frontend, and CI.
- Dependencies/integration:
  - Uses `budget.h` / TTPCI budget core, SAA7146 video-vv helpers, many DVB frontend drivers, and `dvb_ca_en50221`.
  - Analog capture and DVB transport live in the same driver object.
- Risks:
  - Hardware support is almost entirely a switch over subsystem IDs with hard-coded init tables and timing.
  - Several low-level I2C helpers ignore transfer failures; CI presence/removal also leans on timeout side effects.
  - CI reset toggles frontend power as well, so CAM handling and frontend stability are coupled.
- Study notes:
  - Three subsystems are intertwined here: DVB frontend attach, CI CAM transport, and analog capture input.
  - `budget_av_irq()` only forwards `MASK_10` to budget TS handling; CI logic is mostly polling/DEBI driven in this file.
