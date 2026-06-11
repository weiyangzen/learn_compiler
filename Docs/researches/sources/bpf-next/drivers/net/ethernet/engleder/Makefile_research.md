# Research: sources/bpf-next/drivers/net/ethernet/engleder/Makefile

Source group: `group-002447-753649c4d895`
Grouped report: `Docs/researches/groups/group-002447-753649c4d895_research.md`

## `sources/bpf-next/drivers/net/ethernet/engleder/Makefile`
- Purpose: build recipe for the Engleder TSNEP driver objects.
- Important symbols/configuration: `obj-$(CONFIG_TSNEP) += tsnep.o`; composite object list `tsnep-objs := tsnep_main.o tsnep_ethtool.o tsnep_ptp.o tsnep_tc.o tsnep_rxnfc.o tsnep_xdp.o`; conditional addition `tsnep-$(CONFIG_TSNEP_SELFTESTS) += tsnep_selftests.o`.
- Dependencies: directly mirrors the Kconfig symbols from `Kconfig`.
- Integration role: shows the driver is split into main path, ethtool, PTP, TC, RX flow classification, XDP, and optional self-tests.
- Risks: none in logic, but this file is the authoritative source for subsystem boundaries inside TSNEP.
- Study notes: useful for scoping code reading order; `tsnep_ethtool.c` and `tsnep.h` are only two pieces visible here, so other functionality lives in the listed companion objects.
