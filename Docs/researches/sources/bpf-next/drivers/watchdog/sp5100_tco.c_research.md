# Research: sources/bpf-next/drivers/watchdog/sp5100_tco.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/sp5100_tco.c`
AMD/ATI/Hygon TCO watchdog driver handling several southbridge/FCH register layouts (`sp5100`, `sb800`, `efch`, `efch_mmio`) and probing a PCI SMBus device only to spawn a platform watchdog instance. Key elements are `struct sp5100_tco`, layout selector `tco_reg_layout()`, timer ops `tco_timer_*`, PM/MMIO register access helpers, and the setup path that discovers primary/alternate MMIO bases, enables decode bits, initializes action/timeout, and then registers the watchdog. Integration spans PCI config space, PM index/data ports, optional ACPI MMIO windows, and a platform device/driver pair; risks are the complex chipset-specific resource logic, the global `sp5100_tco_pci`/platform device singleton, and subtle `action` semantics where bit naming (`ACTION_RESET`) does not read naturally.
