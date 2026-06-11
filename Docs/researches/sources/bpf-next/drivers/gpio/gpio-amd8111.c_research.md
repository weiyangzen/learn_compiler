# Research: sources/bpf-next/drivers/gpio/gpio-amd8111.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-amd8111.c`
- Purpose: legacy GPIO driver for AMD 8111 southbridge, discovered by scanning PCI devices but registered as a standalone gpiolib provider rather than a PCI driver.
- Important symbols/config: uses PM base config space to map an I/O port window, then exposes 32 GPIOs through byte registers `AMD_REG_GPIO(i)`; request/free save and restore per-pin original register state in `orig[]`; direction/set paths force software GPIO mode and preserve debounce bits.
- Dependencies/integration/risk/study notes: notable integration choice is manual `for_each_pci_dev()` discovery because the SMBus function is expected to own the PCI device; resource management is older-style (`gpiochip_add_data`, `ioport_map`, global static device state), so lifetime and multi-device assumptions are important study points.
