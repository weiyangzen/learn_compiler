# Research: sources/bpf-next/drivers/media/dvb-frontends/zd1301_demod.h

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/zd1301_demod.h`
- Purpose: public platform-data/API header for the `zd1301_demod` platform driver.
- Important symbols: `struct zd1301_demod_platform_data` with `reg_priv`, `reg_read`, and `reg_write`; exported getters for the owned `dvb_frontend` and `i2c_adapter`.
- Dependencies: platform device APIs, DVB frontend types, I2C adapter type.
- Integration role: parent device provides low-level register transport; consumers retrieve the frontend and bridge bus after probe.
- Risks: callback ABI is minimal and synchronous; no explicit locking or lifetime rules are encoded here.
- Study notes: the header shows the layering clearly: parent transport below, tuner on demod-owned I2C above.
