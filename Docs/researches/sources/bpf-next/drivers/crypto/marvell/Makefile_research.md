# Research: sources/bpf-next/drivers/crypto/marvell/Makefile

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/marvell/Makefile`
- Purpose: top-level build routing for Marvell crypto drivers.
- Important configuration: dispatches to `cesa/`, `octeontx/`, and `octeontx2/` subdirectories based on Kconfig.
