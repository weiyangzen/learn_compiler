# Research: sources/bpf-next/arch/arm/include/asm/mach/pci.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/mach/pci.h`
Purpose: ARM machine-level PCI host bridge interface. Important structures are `hw_pci` and `pci_sys_data`, plus `pci_common_init_dev()`, `pci_map_io_early()`, and some legacy controller declarations (`iop3xx`, `dc21285`). Integration role is classic non-DT ARM PCI host initialization. Risks/study: IRQ swizzling/mapping is per-controller callback-driven, so behavior is highly board-specific.
