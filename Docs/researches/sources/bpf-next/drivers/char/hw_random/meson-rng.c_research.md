# Research: sources/bpf-next/drivers/char/hw_random/meson-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/meson-rng.c`
- Purpose: Amlogic Meson RNG driver with two hardware variants: simple direct-read and S4 seed-ready/run-state sequencing.
- Important symbols: per-compatible `struct meson_rng_priv` choosing `meson_rng_read` vs `meson_s4_rng_read`, `meson_rng_wait_status()`, optional `"core"` clock.
- Dependencies: platform MMIO, DT match data, hwrng core.
- Integration role: Abstracts variant-specific read semantics behind a shared probe and hwrng registration.
- Risks: Standard path always returns one word regardless of `max`; S4 path uses atomic polling and returns `-EBUSY` on timeout; no explicit init/cleanup hooks.
- Study notes: The S4 variant treats `RNG_S4_CFG` and `RNG_DATA` offsets differently from earlier Meson hardware.
