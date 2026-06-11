# Research: sources/bpf-next/drivers/media/dvb-frontends/lgs8gl5.c

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lgs8gl5.c`
Standalone Legend Silicon LGS-8GL5 DTMB demod driver with simple 8-bit I2C helpers, soft reset, demod start sequencing, basic lock polling, and minimal DVB frontend methods. Important symbols are `struct lgs8gl5_state`, the register macros at top, and the start/init flow that touches both the primary demod address and an unexplained secondary device at `demod_address + 2`.

Integration is direct via `lgs8gl5_attach()` and standard `dvb_frontend_ops` for DTMB. Risks/study notes: `update_reg()`/`update_alt_reg()` read then overwrite rather than mask-update, several frontend reports are hardcoded or stubbed (`read_ber`, `read_ucblocks`, fixed transmission params in `get_frontend`), and tuning supports only 8 MHz bandwidth.
