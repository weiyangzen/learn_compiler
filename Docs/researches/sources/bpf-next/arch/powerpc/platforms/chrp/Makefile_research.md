# Research: sources/bpf-next/arch/powerpc/platforms/chrp/Makefile

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/chrp/Makefile`
Purpose: build composition for CHRP platform objects.

Important symbols/configuration: always builds `setup.o time.o pegasos_eth.o pci.o`; conditionally adds `smp.o` and `nvram.o`.

Dependencies: `CONFIG_SMP`, `CONFIG_NVRAM`.

Integration role: shows the platform baseline versus optional SMP/NVRAM support.

Risks: `pegasos_eth.o` is always linked for CHRP even though only some machines use it; runtime checks must keep it inert.

Study notes: good map for which files matter at boot versus machine-specific sidecars.
