# Research: sources/bpf-next/arch/powerpc/platforms/powermac/pmac.h

Source group: `group-000845-33aa4380c44b`
Grouped report: `Docs/researches/groups/group-000845-33aa4380c44b_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/pmac.h`
- Purpose: local header for the powermac platform directory, declaring cross-file entry points and shared globals used by `setup.c` and companion source files.
- Important symbols/config: exported state such as `pmac_newworld`, `psurge_secondary_virq`, `pmac_pci_controller_ops`, and prototypes for feature, PCI, NVRAM, PIC, SMP, and time functions.
- Dependencies: includes `<asm/pmac_feature.h>` and core PCI/IRQ headers; this header is platform-local glue rather than a public UAPI/kernel-wide interface.
- Integration role: provides the common contract across the platform implementation files in this group.
- Risks: declarations include some symbols not visibly defined in this subset (`pmac_nvram_update`, bytewise NVRAM helpers), so consumers depend on broader repo consistency.
- Study notes: useful as an index of platform subsystems and their init ordering hooks.
