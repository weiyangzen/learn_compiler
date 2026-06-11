# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/storcenter.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/storcenter.c`
Purpose: IOMEGA StorCenter board support.

Important symbols/configuration: OF population, MPC10x-based PCI setup using map B constants, MPIC init with PCI and internal interrupt ISUs, and simple restart loop setting `MSR_IP`.

Dependencies: `mpc10x.h`, MPIC, indirect PCI, OF.

Integration role: close sibling to Linkstation with different branding and interrupt geometry.

Risks: no explicit power-off/halt hooks beyond restart; comments still mention “turbostation,” suggesting copy-derived maintenance risk. PCI bridge setup is compiled out under `!CONFIG_PCI`.

Study notes: minimal board file; good to use for pattern recognition across MPC10x platforms.
