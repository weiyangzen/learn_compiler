# Research: sources/bpf-next/drivers/soc/fsl/dpio/Makefile

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/dpio/Makefile`
- Purpose: builds the DPAA2 DPIO driver stack as a composite object.
- Important symbols/config: `fsl-mc-dpio-objs := dpio.o qbman-portal.o dpio-service.o dpio-driver.o`.
- Dependencies/integration: only built under `CONFIG_FSL_MC_DPIO`.
- Risks: object grouping shows the layering: MC command API, portal engine, service layer, and MC bus driver.
