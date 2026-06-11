# Research: sources/bpf-next/drivers/media/dvb-frontends/lnbp21.c

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lnbp21.c`
Shared implementation for LNBP21 and LNBH24 SEC/LNB power chips using a one-byte config register plus optional override masks. Core behavior is `lnbp21_set_voltage()`, `lnbp21_enable_high_lnb_voltage()`, `lnbp21_set_tone()`, and common helper `lnbx2x_attach()` that installs SEC callbacks on an existing frontend.

Dependencies are DVB frontend SEC hooks and raw I2C writes; integration exports both `lnbp21_attach()` and `lnbh24_attach()` with different default chip address/config values. Risks/study notes: there is no explicit chip ID readback, presence detection is just “can write OFF state”, tone control may be suppressed when `override_clear` masks `LNBH24_TEN`, and overrides are reapplied on every operation.
