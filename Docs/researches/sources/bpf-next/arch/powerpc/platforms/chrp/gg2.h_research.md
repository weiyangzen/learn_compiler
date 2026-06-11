# Research: sources/bpf-next/arch/powerpc/platforms/chrp/gg2.h

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/chrp/gg2.h`
Purpose: register and memory-map definitions for the Golden Gate II chipset used on LongTrail-class CHRP systems.

Important symbols/configuration: fixed physical windows (`GG2_PCI_MEM_BASE`, `GG2_PCI_CONFIG_BASE`, etc.), per-register offsets for bridge/DRAM/cache/error control, and external `gg2_pci_config_base`.

Dependencies: none beyond I/O mapping consumers.

Integration role: supports LongTrail-specific PCI config access and CPU info reporting in `pci.c`/`setup.c`.

Risks: hard-coded chipset layout; misuse of offsets or endian assumptions would corrupt bridge state.

Study notes: this header is pure hardware ABI; later code uses it for PCI config space access and board introspection.
