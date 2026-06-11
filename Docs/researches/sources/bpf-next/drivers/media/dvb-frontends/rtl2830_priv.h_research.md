# Research: sources/bpf-next/drivers/media/dvb-frontends/rtl2830_priv.h

Source group: `group-002119-92436004e0fa`
Grouped report: `Docs/researches/groups/group-002119-92436004e0fa_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/rtl2830_priv.h`
Private state and helper type definitions for RTL2830. `struct rtl2830_dev` carries regmap, mux core, frontend instance, PID filter bitmap, sleep/state flags, and BER counters; `struct rtl2830_reg_val_mask` supports the init script table. This header ties together Linux subsystems used by `rtl2830.c`: DVB core, regmap, i2c-mux, bitops, math64, and `int_log`. Study note: the cached BER counters here are what make DVBv3-style `read_ber()` possible from cumulative DVBv5 stats.
