# Research: sources/bpf-next/drivers/net/ethernet/chelsio/Kconfig

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/Kconfig`
Kconfig menu for Chelsio Ethernet drivers. It defines the vendor gate and per-generation driver options, plus related optional features.

Important symbols/configuration: `NET_VENDOR_CHELSIO` vendor menu; `CHELSIO_T1`, `CHELSIO_T3`, `CHELSIO_T4`, `CHELSIO_T4VF`; feature toggles `CHELSIO_T1_1G`, `CHELSIO_T4_DCB`, `CHELSIO_T4_FCOE`; hidden/common `CHELSIO_LIB`; inline crypto sub-Kconfig inclusion.

Dependencies/integration: selects build-time dependencies like `CRC32`, `MDIO`, `FW_LOADER`, `ZLIB_DEFLATE`; constrains T4 with `PCI`, optional TLS, and optional PTP clock support. It drives which Chelsio subdirectories the Makefiles build.

Risks: feature dependencies are strict and hardware-generation-specific; `CHELSIO_LIB` is tristate without a prompt, so it is intended as an internal dependency carrier.

Study notes: this file is the entrypoint for understanding which Chelsio codepaths are even compiled. Module names are documented here (`cxgb`, `cxgb3`, `cxgb4`, `cxgb4vf`).
