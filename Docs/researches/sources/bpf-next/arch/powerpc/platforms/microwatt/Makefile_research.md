# Research: sources/bpf-next/arch/powerpc/platforms/microwatt/Makefile

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/microwatt/Makefile`
Purpose: build list for Microwatt platform.

Important symbols/configuration: always builds `setup.o` and `rng.o`; `smp.o` only with `CONFIG_SMP`.

Dependencies: `CONFIG_SMP`.

Integration role: shows the platform has a tiny core plus optional SMP bootstrap.

Risks: none.

Study notes: minimal footprint matches the small platform abstraction.
