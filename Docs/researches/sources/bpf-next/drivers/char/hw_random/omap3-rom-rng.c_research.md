# Research: sources/bpf-next/drivers/char/hw_random/omap3-rom-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/omap3-rom-rng.c`
OMAP3 ROM-assisted RNG driver that does not talk to MMIO directly; instead it stores a ROM call pointer (`rom_rng_call`) from platform data and uses it to initialize, reset, and fetch 4-byte hardware random values. The hwrng `read` callback is selected from OF match data, while runtime-style power actions are implemented by enabling/disabling the `"ick"` clock and invoking ROM commands like `RNG_GEN_PRNG_HW_INIT` and `RNG_RESET`. Risk/study note: the driver enables runtime PM and uses `pm_runtime_get_sync()/put_autosuspend()`, but the visible PM ops are wired with `SET_SYSTEM_SLEEP_PM_OPS`, not `SET_RUNTIME_PM_OPS`, so the PM model deserves scrutiny.
