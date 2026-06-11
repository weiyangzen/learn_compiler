# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/Makefile

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/Makefile`
Build recipe for the Chelsio T1 `cxgb` driver.

Important symbols/configuration: always builds `cxgb.o` when `CONFIG_CHELSIO_T1=y/m`; optional 1G support adds `mv88e1xxx.o` and `vsc7326.o` via `cxgb-$(CONFIG_CHELSIO_T1_1G)`; base object list is `cxgb2.o espi.o tp.o pm3393.o sge.o subr.o mv88x201x.o my3126.o`.

Dependencies/integration: ties the T1/T2 core to PHY/MAC support objects and the optional 1G pieces exposed in Kconfig.

Risks: object composition changes with `CHELSIO_T1_1G`, so any code research on runtime behavior should check whether those PHY support files are actually compiled in.

Study notes: this is the quickest inventory of the T1 driver’s major implementation units.
