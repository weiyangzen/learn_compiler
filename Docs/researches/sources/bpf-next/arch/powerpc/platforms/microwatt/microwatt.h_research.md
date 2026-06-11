# Research: sources/bpf-next/arch/powerpc/platforms/microwatt/microwatt.h

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/microwatt/microwatt.h`
Purpose: internal declarations for Microwatt RNG and SMP setup.

Important symbols/configuration: `microwatt_rng_init()`, `microwatt_init_smp()`.

Dependencies: shared by `setup.c`, `rng.c`, `smp.c`.

Integration role: small local interface.

Risks: none.

Study notes: header confirms the platform-specific responsibilities are intentionally narrow.
