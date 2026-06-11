# Research: sources/bpf-next/drivers/char/hw_random/iproc-rng200.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/iproc-rng200.c`
- Purpose: Broadcom iProc/STB RNG200 driver with restart-on-fault logic.
- Important symbols: `iproc_rng200_restart()` resets RNG/RBG blocks and clears interrupts, `iproc_rng200_read()` checks failure bits and drains FIFO, init/cleanup just toggle `RNG_RBGEN`.
- Dependencies: platform MMIO, DT compatibles for several Broadcom SoCs, hwrng core.
- Integration role: Provides a robust read path that attempts one in-band hardware reset when NIST/master-fail bits appear.
- Risks: Only one reset attempt per read call; wait path can spin up to one second with microsecond sleeps; no PM/runtime gating.
- Study notes: Partial-word tail handling copies from a 32-bit temp, so callers can request arbitrary byte counts.
