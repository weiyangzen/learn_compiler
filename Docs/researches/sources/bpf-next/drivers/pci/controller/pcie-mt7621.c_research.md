# Research: sources/bpf-next/drivers/pci/controller/pcie-mt7621.c

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-mt7621.c`
- Purpose: MT7621/related Ralink-style MediaTek PCIe host driver with simple root-port config access, explicit RC/endpoint reset sequencing, per-port PHY control, and DT-driven multi-port enumeration.
- Important symbols/configuration: `struct mt7621_pcie_port` tracks one port’s base, clock, PHY, reset lines, optional GPIO reset, slot, and `enabled` state. Config access uses `PCI_CONF1_EXT_ADDRESS()` through `RALINK_PCI_CONFIG_ADDR/DATA`. Reset polarity depends on `resets_inverted`, selected via `soc_device_match()` for revision `"E2"`.
- Dependencies: OF child parsing for ports, reset controls, GPIO descriptors, clocks, PHY framework, PCI host bridge core.
- Integration role: `mt7621_pcie_probe()` parses DT resources, initializes/reset-sequences ports, disables unused links, programs MEM/IO windows via host resources, then registers a standard `pci_host_bridge`.
- Risks: Byte/word config writes are not abstracted; config helpers assume direct 32-bit controller access. Port 1 is treated specially in `mt7621_pcie_init_ports()` (`slot == 1` bypasses PHY init), so behavior is hardware-specific and non-obvious. Failure paths sometimes drop ports from the list without freeing all resources explicitly, relying on devm and later reset cleanup.
- Study notes: The bring-up flow is easiest to understand in order: `parse_dt` -> `reset_assert/deassert` -> `init_ports` -> `enable_ports`. Watch the slot-0/slot-1 coupling around PHY power-off when links are absent.
