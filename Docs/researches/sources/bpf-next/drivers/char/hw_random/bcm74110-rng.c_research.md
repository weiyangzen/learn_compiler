# Research: sources/bpf-next/drivers/char/hw_random/bcm74110-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/bcm74110-rng.c`
- Purpose: Broadcom BCM74110 FIFO-based RNG driver.
- Important symbols: `HOST_FIFO_COUNT`, `HOST_FIFO_DATA`, `bcm74110_rng_read()` with bounded microsecond wait/retry, singleton `bcm74110_hwrng` whose `priv` is set in probe.
- Dependencies: platform MMIO, DT compatible `"brcm,bcm74110-rng"`, hwrng core.
- Integration role: Reads FIFO occupancy and drains up to caller buffer size in words.
- Risks: Uses a global `struct hwrng`, so multiple device instances would alias state; timeout path returns 0 rather than error when FIFO stays empty; no init/cleanup hooks.
- Study notes: “Underrun” here means no FIFO data became available soon enough, not a hardware fault.
