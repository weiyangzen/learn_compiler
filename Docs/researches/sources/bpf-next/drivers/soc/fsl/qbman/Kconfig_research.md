# Research: sources/bpf-next/drivers/soc/fsl/qbman/Kconfig

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/Kconfig`
- Purpose: configuration menu for the DPAA1 framework, BMan/QMan drivers, and their self-tests.
- Important symbols/config: `FSL_DPAA` gates the framework; `FSL_DPAA_CHECKING` enables extra assertions; `FSL_BMAN_TEST`, `FSL_BMAN_TEST_API`, `FSL_QMAN_TEST`, `FSL_QMAN_TEST_API`, `FSL_QMAN_TEST_STASH` control self-tests.
- Dependencies/integration: requires 64-bit DMA addresses and BookE/LayerScape/COMPILE_TEST context.
- Risks: test options assume affine portals and real hardware behavior; enabling checking can affect performance.
