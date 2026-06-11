# Research: sources/bpf-next/arch/powerpc/platforms/pasemi/msi.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pasemi/msi.c`
Purpose: MSI support for PA Semi MPIC systems.

Important symbols/configuration: 16-vector chunk allocation policy, magic MSI address `0xfc080000`, IRQ chip wrapper around MPIC + PCI MSI masking, setup/teardown callbacks installing virq mappings from MPIC MSI bitmap, and `mpic_pasemi_msi_init()` which attaches these callbacks to all PHBs.

Dependencies: MPIC internals, MSI bitmap allocator, PCI MSI core, hose list traversal.

Integration role: gives PA Semi PCI devices message-signaled interrupt capability using MPIC-managed sources.

Risks: allocates 16 hwirqs per MSI descriptor regardless of actual vector need, which can waste scarce MSI space. Comments say MSI-X is “untested.” Shared global `msi_mpic` assumes one relevant MPIC instance.

Study notes: key conceptual point is that device MSI data is an offset (`hwirq - 0x200`) written to a fixed address, not a fully formed vector.
