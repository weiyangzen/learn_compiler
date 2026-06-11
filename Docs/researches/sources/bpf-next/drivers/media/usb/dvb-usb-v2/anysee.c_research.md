# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/anysee.c

Source group: `group-002247-51405d1538a4`
Grouped report: `Docs/researches/groups/group-002247-51405d1538a4_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/anysee.c`
- Purpose: device driver for Anysee USB receivers, supporting multiple hardware generations and delivery systems, including demod/tuner selection, GPIO-style frontend switching, RC polling, and CI access.
- Important symbols/config: `anysee_ctrl_msg()` implements the unusual “1 send + 2 receive” bulk exchange and sequence byte at offset 60; `anysee_master_xfer()` maps I2C transactions onto vendor commands; `anysee_read_config()` captures hardware ID; `anysee_frontend_attach()` and `anysee_tuner_attach()` fan out across many hardware IDs; CI support is implemented via `dvb_ca_en50221`.
- Dependencies/integration: uses `anysee.h`, `dvb_usb.h`, many demod/tuner drivers (`mt352`, `zl10353`, `tda10023`, `cx24116`, `stv0900`, `stv6110`, `tda18212`, `cxd2820r`, `isl6423`, `dvb-pll`), and dvb-usb property callbacks including `frontend_ctrl`, `streaming_ctrl`, `init`, and `exit`.
- Risks: hardware detection is heuristic and partly probe-based (`TDA18212` presence via raw I2C read); GPIO register programming differs per PCB revision; CI and shared-tuner setups copy tuner ops between frontends, which is subtle state sharing.
- Study notes: the long hardware comment block is operationally important, not just documentation; it explains why `frontend_ctrl()` and attach paths manipulate `REG_IO*` bits differently for each `ANYSEE_HW_*`.
