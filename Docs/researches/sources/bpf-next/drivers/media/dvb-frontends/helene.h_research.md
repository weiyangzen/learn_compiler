# Research: sources/bpf-next/drivers/media/dvb-frontends/helene.h

Source group: `group-002116-f424c0d2916d`
Grouped report: `Docs/researches/groups/group-002116-f424c0d2916d_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/helene.h`
Configuration/interface header for HELENE, defining the crystal enum, `struct helene_config`, and terrestrial/satellite attach APIs with Kconfig stubs. Its integration role is significant because parent drivers must provide the I2C address, crystal selection, the optional RF-path callback, and the frontend pointer for probe mode. Study note: `xtal_freq_mhz` and `xtal` coexist; only `xtal` is visibly consumed in `helene.c`, so callers should verify which field actually matters in their path.
