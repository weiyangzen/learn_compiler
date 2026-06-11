# Research: sources/bpf-next/drivers/edac/fsl_ddr_edac.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/fsl_ddr_edac.c`
- Purpose: Freescale/NXP DDR memory-controller EDAC driver for several PowerPC and Layerscape/i.MX9 SoCs.
- Important symbols: MMIO access helpers `ddr_reg_addr()`, `ddr_in32()`, `ddr_out32()`, ECC helpers `calculate_ecc()`, `syndrome_from_bit()`, `sbe_ecc_decode()`, core handlers `fsl_mc_check()`, `fsl_mc_err_probe()`, `fsl_mc_err_remove()`.
- Dependencies: platform/of resource APIs, EDAC MC core, register constants in `fsl_ddr_edac.h`, optional debug sysfs attributes under `CONFIG_EDAC_DEBUG`.
- Integration role: maps controller registers, detects ECC enablement, populates `mem_ctl_info`, registers either polling (`mci->edac_check`) or interrupt-based handling, and reports ECC events via `edac_mc_handle_error()`.
- Risks: row lookup is a linear scan across `mci->nr_csrows`; out-of-range PFNs are logged but still passed to EDAC with the computed `row_index`. The code explicitly lacks 32-bit bus-width SBE decode support.
- Study notes: `TYPE_IMX9` changes register addressing substantially by splitting inject/error blocks, so `ddr_reg_addr()` is the key abstraction to understand first.
