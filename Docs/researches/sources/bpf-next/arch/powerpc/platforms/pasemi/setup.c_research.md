# Research: sources/bpf-next/arch/powerpc/platforms/pasemi/setup.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pasemi/setup.c`
Purpose: top-level PA Semi machine definition, restart/shutdown logic, interrupt setup, SMP timebase coordination, machine-check diagnostics, and OF platform publication.

Important symbols/configuration: `define_machine(pasemi)`, `pas_probe()`, `pas_setup_arch()`, `pas_init_IRQ()`, `pas_machine_check_handler()`, optional Nemo shutdown/RTC/i8259 cascade pieces, MCE register capture via `pas_setup_mce_regs()`, and SMP ops including custom timebase transfer.

Dependencies: MPIC, i8259 for Nemo, IOMMU early init, PA Semi PCI/idle/time helpers, OF device population, PCI device IDs for error register discovery.

Integration role: central platform orchestration for PA Semi SoCs, including special-case Nemo behavior.

Risks: many hard-coded MMIO addresses (`reset_reg`, Nemo PLD, various MCE config offsets). `pas_machine_check_handler()` only treats recoverability based on SRR1 bit state after dumping extensive diagnostics. NMI support depends on MPIC “nmi-source” property and direct `mpic_get_mcirq()` inspection.

Study notes: this is the platform hub. Follow lifecycle: `pas_probe()` does earliest compatibility/IOMMU decisions; `pas_setup_arch()` maps reset; `pas_init_IRQ()` builds MPIC/Nemo cascade; late init publishes devices and MCE debug mappings.
