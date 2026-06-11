# Research: sources/bpf-next/sound/soc/codecs/rt711-sdw.c

Source group: `group-004317-c8dc029309a5`
Grouped report: `Docs/researches/groups/group-004317-c8dc029309a5_research.md`

## `sources/bpf-next/sound/soc/codecs/rt711-sdw.c`
SoundWire transport/regmap wrapper for the non-SDCA RT711 driver: it defines readable/volatile register windows, custom `reg_read`/`reg_write` shims for HDA verb/index access, slave property discovery, interrupt dispatch, PM handling, and SDW probe/remove glue. Its core integration role is bridging the SoundWire register model to `rt711.c` via `rt711_init()`, `rt711_io_init()`, and `rt711_clock_config()`, while caching state with `REGCACHE_MAPLE` and synchronizing only selected regions on resume. Main risks are concentrated in `rt711_sdw_read()` using `*val` before populating it in several branches, complex register-class decoding that is easy to regress, and interrupt/PM sequencing that depends on `disable_irq_lock` and deferred work ordering.
