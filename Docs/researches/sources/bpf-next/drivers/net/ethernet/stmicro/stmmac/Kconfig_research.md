# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/Kconfig

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/Kconfig`
Purpose: main configuration surface for the Synopsys STMMAC/DWMAC core plus platform/PCI glue drivers. Important configuration: `STMMAC_ETH` selects core dependencies like `PHYLINK`, `PAGE_POOL`, `NET_DEVLINK`, `PCS_XPCS`; suboptions split into selftests, platform bus support, many SoC glue layers (`DWMAC_*`), and PCI variants (`DWMAC_INTEL`, `STMMAC_PCI`, etc.). Integration role: this file defines how the generic MAC core composes with per-SoC/per-bus wrappers. Risks/study notes: many glue layers depend on `OF` and `COMPILE_TEST`; platform defaults vary by architecture, so build coverage is broad but runtime correctness remains DT/platform-specific.
