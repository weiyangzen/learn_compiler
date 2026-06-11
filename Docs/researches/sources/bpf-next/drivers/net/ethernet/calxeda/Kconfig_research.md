# Research: sources/bpf-next/drivers/net/ethernet/calxeda/Kconfig

Source group: `group-002422-78c8d685ddb1`
Grouped report: `Docs/researches/groups/group-002422-78c8d685ddb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/calxeda/Kconfig`
- Defines a single driver option: `NET_CALXEDA_XGMAC`.
- Configuration depends on `HAS_IOMEM` and `ARCH_HIGHBANK || COMPILE_TEST`, and selects `CRC32`.
- Integration role: gates building the Calxeda XGMAC Ethernet driver on the intended architecture or compile-test coverage.
- Risk/study note: only the config stub is visible here; the actual `xgmac` implementation is not included in this work item, so no code-path analysis is possible beyond the build contract.
