# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/Makefile

Source group: `group-002429-712b212ba959`
Grouped report: `Docs/researches/groups/group-002429-712b212ba959_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/Makefile`
- Purpose: Kbuild entry for the Chelsio T3 (`cxgb3`) driver.
- Important symbols/configuration: `obj-$(CONFIG_CHELSIO_T3) += cxgb3.o`; `cxgb3-objs` aggregates main driver, PHY backends (`ael1002.o`, `vsc8211.o`, `aq100x.o`), hardware blocks (`t3_hw.o`, `mc5.o`, `xgmac.o`, `sge.o`, `l2t.o`), and offload support (`cxgb3_offload.o`).
- Dependencies: Kconfig symbol `CONFIG_CHELSIO_T3`; object list defines the build composition boundary for this subset.
- Integration role: useful roadmap of which source files form the core module and which PHY/MAC helpers are linked in.
- Risks/study notes: no conditional per-PHY objects here, so support selection is likely runtime/board-table based rather than build-time modular within `cxgb3`.
