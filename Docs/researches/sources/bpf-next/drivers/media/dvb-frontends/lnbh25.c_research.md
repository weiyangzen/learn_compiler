# Research: sources/bpf-next/drivers/media/dvb-frontends/lnbh25.c

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lnbh25.c`
Driver for the ST LNBH25 LNB supply controller, attaching SEC voltage control to an existing frontend by storing private I2C state in `fe->sec_priv`. Important pieces are `struct lnbh25_priv`, the `config[3]` write buffer starting at register `0x02`, `lnbh25_set_voltage()`, and post-write fault checking via `lnbh25_read_vmon()`.

Integration is simple: `lnbh25_attach()` allocates state, initializes the chip to OFF, and overrides `release_sec`/`set_voltage`. Risks/study notes: the configured I2C address is right-shifted by one before use, voltage monitor reads six status bytes but only checks the first, and the device is treated as absent if even OFF-state initialization fails.
