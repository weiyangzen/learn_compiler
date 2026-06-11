# Research: sources/bpf-next/drivers/char/hw_random/xgene-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/xgene-rng.c`
APM X-Gene RNG driver with both data-path support and health/alarm handling: it programs FROs and alarm thresholds, reads up to 16 bytes when `READY_MASK` is set, and services IRQs that report statistical-test or shutdown-overflow failures. Integration uses a platform driver, optional clock enable, alarm IRQ, and `device_init_wakeup()`, while `xgene_rng_chk_overflow()` contains the recovery policy for FRO shutdowns within a moving one-minute window. Risk/study note: the driver uses a single global `struct hwrng xgene_rng_func` whose `.priv` is overwritten at probe time, so multiple device instances would contend on shared state.
