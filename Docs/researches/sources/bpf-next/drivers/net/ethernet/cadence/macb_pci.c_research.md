# Research: sources/bpf-next/drivers/net/ethernet/cadence/macb_pci.c

Source group: `group-002422-78c8d685ddb1`
Grouped report: `Docs/researches/groups/group-002422-78c8d685ddb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/cadence/macb_pci.c`
- Thin PCI wrapper that exposes a Cadence GEM PCI device as a platform device consumed by the core `"macb"` platform driver.
- Important symbols:
  - `PCI_DEVICE_ID_CDNS_MACB` is the only supported PCI ID.
  - `macb_probe()` enables the PCI device, sets bus mastering, constructs memory/IRQ resources, registers fixed-rate `pclk`/`hclk`, and registers a platform device named `"macb"`.
  - `macb_remove()` unregisters the platform device and fixed-rate clocks.
- Dependencies: PCI core, platform device core, common clock framework, and the platform-side `struct macb_platform_data` from `macb.h`.
- Integration role: avoids duplicating the MACB/GEM data path by adapting PCI enumeration into the platform-driver model expected by `macb_main.c`.
- Risks:
  - Only `pclk` and `hclk` are provided; no `tx_clk`, `rx_clk`, or `tsu_clk`, so the platform driver must tolerate those being absent.
  - Resource construction assumes BAR0 MMIO and IRQ vector 0; no variant logic is visible here.
  - Fixed clock unregister order depends on successful platform-device creation and stored platdata lifetime.
- Study note: this file is mostly glue; the actual behavior remains in `macb_main.c`.
