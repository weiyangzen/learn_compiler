# Research: sources/bpf-next/drivers/char/hw_random/histb-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/histb-rng.c`
- Purpose: Hisilicon STB RNG driver with configurable post-processing depth exposed through sysfs.
- Important symbols: `histb_rng_init()` sets source, post-processing, and drop mode; `histb_rng_wait()` polls `DATA_COUNT`; `DEVICE_ATTR_RW(depth)` exposes `POST_PROCESS_DEPTH`.
- Dependencies: platform MMIO, DT compatible `"hisilicon,histb-rng"`, hwrng core, device attribute groups.
- Integration role: Platform hwrng provider plus a tunable quality/latency knob via sysfs.
- Risks: `histb_rng_read()` does pointer arithmetic on `void *data`, relying on compiler extension; wait path logs via global `pr_err` not device-specific; depth changes are unsynchronized with reads.
- Study notes: Comments document latency impact of `depth`, making this one of the few drivers with a user-visible quality/performance control.
