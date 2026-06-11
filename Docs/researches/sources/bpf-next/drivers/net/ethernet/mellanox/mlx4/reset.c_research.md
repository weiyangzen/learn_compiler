# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/reset.c

Source group: `group-002552-11e7bfb0c786`
Grouped report: `Docs/researches/groups/group-002552-11e7bfb0c786_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/reset.c`
- Purpose: performs a low-level HCA reset by hitting device MMIO reset registers, waiting for PCI re-enumeration, and restoring PCI config state.
- Important symbols: `mlx4_reset()` only. Key constants are the reset BAR0 window (`MLX4_RESET_BASE/SIZE`), semaphore/reset offsets, and timeout values.
- Configuration/state: saves 256 bytes of PCI config space except dwords 22 and 23, grabs a hardware semaphore to exclude flash updates, writes a byte-swapped reset value, waits for vendor ID to reappear, then restores PCIe device/link control and standard config registers.
- Dependencies: PCI config helpers, `pci_pcie_cap()`, `ioremap()/iounmap()`, MMIO `readl/writel()`, sleep/jiffies timeout logic, and `dev->persist->pdev`.
- Integration role: this is an emergency/device-management path for reinitializing the adapter while preserving enough PCI state for the OS to keep talking to it afterward.
- Risks: reset sequencing is hardware-sensitive; failure after reset can leave the device inaccessible. The comment questions whether 256 bytes are sufficient for PCIe config preservation, so extended config state may be omitted. Semaphore timeout or missing device return both abort recovery.
- Study notes: the recovery model is “save config -> assert reset -> poll PCI presence -> restore config.” This file is self-contained and mostly about correct ordering and timeout handling rather than mlx4 resource policy.
