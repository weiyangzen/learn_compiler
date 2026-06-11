# Research: sources/bpf-next/drivers/net/ethernet/broadcom/asp2/Makefile

Source group: `group-002398-15ef66195ca1`
Grouped report: `Docs/researches/groups/group-002398-15ef66195ca1_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/Makefile`
- Purpose: object composition for the Broadcom ASP 2.0 driver.
- Important symbols/configuration: `bcm-asp-objs := bcmasp.o bcmasp_intf.o bcmasp_ethtool.o` shows the driver is split into core/platform logic, per-interface datapath logic, and ethtool support.
- Dependencies: built only when `CONFIG_BCMASP` is enabled through the parent Makefile/Kconfig.
- Integration role: defines the internal module layout and confirms there are exactly three compilation units in this subset.
- Risks: none beyond build composition.
- Study notes: use this file as the roadmap for reading order: `bcmasp.c` owns probe/shared resources, `bcmasp_intf.c` owns netdev runtime and DMA path, `bcmasp_ethtool.c` owns control-plane/user-visible diagnostics.
