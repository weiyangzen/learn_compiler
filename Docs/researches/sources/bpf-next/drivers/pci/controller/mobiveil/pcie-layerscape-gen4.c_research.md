# Research: sources/bpf-next/drivers/pci/controller/mobiveil/pcie-layerscape-gen4.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/mobiveil/pcie-layerscape-gen4.c`
- Purpose: NXP Layerscape Gen4 host driver built on the Mobiveil PCIe host core, adding link-state detection, interrupt handling, and reset/reinit logic.
- Important symbols/configuration: `struct ls_g4_pcie` extends `mobiveil_pcie` with a delayed work item and IRQ. `ls_g4_pcie_link_up()` checks PF LTSSM state for L0. `ls_g4_pcie_isr()` watches `PAB_INTP_RESET` and schedules `ls_g4_pcie_reset()`, which clears bridge bus reset, reinitializes hardware via `ls_g4_pcie_reinit_hw()`, and re-enables interrupts.
- Dependencies: Mobiveil core APIs (`mobiveil_pcie_host_probe`, `mobiveil_host_init`, CSR read/write helpers), delayed work, DT `msi-parent`, and PF/LUT MMIO offsets inside the Mobiveil address space.
- Integration role: Probe allocates a host bridge with private `ls_g4_pcie`, sets Mobiveil PAB/RP ops, initializes delayed work, invokes common Mobiveil host probe, then unmasks platform interrupts. The driver’s value is reset recovery after PAB reset events.
- Risks: Reset recovery is timing-sensitive and relies on polling `PF_INT_STAT_PABRST` plus `PAB_ACTIVITY_STAT`. If reinit fails, the delayed work simply returns without restoring interrupts. The platform driver struct only defines `.driver`, relying on `builtin_platform_driver_probe()` for probe binding.
- Study notes: This file is best read alongside shared Mobiveil host code; on its own, it mostly supplies SoC-specific link detection and reset handling rather than full host logic.
