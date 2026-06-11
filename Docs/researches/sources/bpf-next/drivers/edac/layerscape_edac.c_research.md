# Research: sources/bpf-next/drivers/edac/layerscape_edac.c

Source group: `group-001281-e17e2251de90`
Grouped report: `Docs/researches/groups/group-001281-e17e2251de90_research.md`

## `sources/bpf-next/drivers/edac/layerscape_edac.c`
- Purpose: thin OF/platform wrapper for the Freescale/NXP Layerscape DDR EDAC implementation that lives in shared code.
- Key symbols: `fsl_ddr_mc_err_of_match` matches `fsl,qoriq-memory-controller` and `nxp,imx9-memory-controller` and passes `TYPE_IMX9` through `.data`; `fsl_ddr_mc_err_driver` hooks external `fsl_mc_err_probe/remove`.
- Dependencies/integration: depends almost entirely on `fsl_ddr_edac.h` for real behavior; this file mainly arbitrates with GHES and normalizes `edac_op_state` to polling or interrupt mode before registering the platform driver.
- Risks/study notes: there is no local error decode logic here, so understanding behavior requires reading the shared Freescale driver; invalid module-param states are silently coerced to interrupt mode.
