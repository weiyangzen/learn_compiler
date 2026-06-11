# Research: sources/bpf-next/arch/alpha/kernel/sys_nautilus.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_nautilus.c`
- Nautilus platform support for Irongate-based systems: plain ISA IRQ setup, PCI memory-window sizing, power/restart control, and special machine-check handling.
- Important symbols: `nautilus_init_irq`, `nautilus_map_irq`, `nautilus_kill_arch`, `nautilus_machine_check`, `nautilus_init_pci`, vector `nautilus_mv`; resources `irongate_mem` and `busn_resource`.
- Dependencies/integration: uses PCI root-bus bridge APIs directly instead of generic `common_init_pci`, Irongate registers, SRM-aware reboot behavior, and resource-tree management with `request_resource`.
- Risks/study notes: PCI MEM aperture is computed late from bridge sizing and may reclaim RAM above the final window; AGP IRQ 5 on UP1500 is hardcoded as a firmware workaround; machine-check path treats certain system NMIs as recoverable DRAM/ALI error conditions and clears chipset registers directly.
