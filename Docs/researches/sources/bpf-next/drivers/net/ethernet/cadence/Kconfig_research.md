# Research: sources/bpf-next/drivers/net/ethernet/cadence/Kconfig

Source group: `group-002422-78c8d685ddb1`
Grouped report: `Docs/researches/groups/group-002422-78c8d685ddb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/cadence/Kconfig`
- Defines the Cadence Ethernet driver menu and three build-time knobs: `NET_VENDOR_CADENCE`, `MACB`, `MACB_USE_HWSTAMP`, and `MACB_PCI`.
- `MACB` is the core Cadence MACB/GEM driver gate. It depends on `HAS_DMA`, `COMMON_CLK`, and `PTP_1588_CLOCK_OPTIONAL`, and selects `PHYLINK` and `CRC32`, which matches the driver’s phylink integration and software FCS handling paths.
- `MACB_USE_HWSTAMP` is a narrower PTP/timestamping switch layered on top of `MACB`; it requires `PTP_1588_CLOCK` and defaults to `y`. This matters because `macb_ptp.c` is only built when this is enabled.
- `MACB_PCI` builds the PCI wrapper module around the same core MACB implementation; it depends on both `MACB` and `PCI`.
- Integration role: this file controls whether the Cadence platform driver, optional PTP support, and optional PCI wrapper are present in the kernel image.
- Risk/study note: timestamp support is split across two config levels. `MACB` can build without full PTP support, but code paths in headers use `IS_ENABLED(CONFIG_MACB_USE_HWSTAMP)`, so feature availability is partly compile-time and partly runtime-capability-based.
