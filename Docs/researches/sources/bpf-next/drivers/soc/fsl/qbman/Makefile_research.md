# Research: sources/bpf-next/drivers/soc/fsl/qbman/Makefile

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/Makefile`
- Purpose: build composition for DPAA1 BMan/QMan core code and optional tests.
- Important symbols/config: core objects `bman_ccsr.o qman_ccsr.o bman_portal.o qman_portal.o bman.o qman.o dpaa_sys.o`; test object groupings for BMan and QMan.
- Dependencies/integration: driven by `CONFIG_FSL_DPAA` and test symbols.
- Risks: indicates large subsystem layering not fully present in this subset.
