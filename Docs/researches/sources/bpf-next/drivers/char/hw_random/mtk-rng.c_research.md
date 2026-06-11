# Research: sources/bpf-next/drivers/char/hw_random/mtk-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/mtk-rng.c`
- Purpose: Mediatek RNG driver with clock control and runtime PM autosuspend.
- Important symbols: `mtk_rng_init()` enables clock and `RNG_EN`, `mtk_rng_wait_ready()` polls `RNG_READY`, `rng.quality = 900`, PM ops call init/cleanup when `CONFIG_PM`.
- Dependencies: platform MMIO, named `"rng"` clock, runtime PM, DT compatibles for MT7986/MT7623.
- Integration role: Platform hwrng provider optimized for power gating between reads.
- Risks: `pm_runtime_get_sync()` return value in read is ignored; read only handles whole `u32`s; non-PM and PM builds differ materially in where init/cleanup are wired.
- Study notes: If `wait` is false and no word is ready, driver returns `0`; if `wait` is true and nothing is ever ready, it returns `-EIO`.
