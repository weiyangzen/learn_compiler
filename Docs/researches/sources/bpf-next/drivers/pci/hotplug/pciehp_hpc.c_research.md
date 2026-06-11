# Research: sources/bpf-next/drivers/pci/hotplug/pciehp_hpc.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/pciehp_hpc.c`
Purpose: hardware-facing PCIe hotplug controller logic: command issue/wait (`pcie_write_cmd*()`), IRQ/poll handling (`pciehp_isr()`, `pciehp_ist()`, `pciehp_poll()`), notification enable/disable, link/presence interrogation, power/indicator control, reset/link-change suppression, and controller initialization (`pcie_init()`). Dependencies/integration: heavily depends on PCIe capability registers, runtime PM, DPC/AER interactions, DMI quirks, and feeds `pending_events` consumed by `pciehp_ctrl.c`; risks are spec/quirk-heavy timing paths (`cmd_busy`, Command Completed errata), mixed IRQ-thread/poll behavior, and nontrivial ignored-event logic for DPC/reset-induced link flaps.
