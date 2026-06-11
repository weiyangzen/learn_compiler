# Research: sources/bpf-next/drivers/edac/fsl_ddr_edac.h

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/fsl_ddr_edac.h`
- Purpose: register map, bit definitions, platform flags, and private data for the Freescale DDR EDAC driver.
- Important symbols: controller offsets like `FSL_MC_ERR_DETECT`, `FSL_MC_ERR_DISABLE`, `FSL_MC_ERR_SBE`; config bits like `DSC_ECC_EN`, `DDR_EDE_SBE`, `DDR_EDE_MBE`; `TYPE_IMX9`; `struct fsl_mc_pdata`.
- Dependencies: EDAC logging macro `fsl_mc_printk()` wraps `edac_mc_chipset_printk()`.
- Integration role: central ABI for `fsl_ddr_edac.c`, especially MMIO layout, error bit decoding, and saved controller state across probe/remove.
- Risks: this header hardcodes SoC-specific register offsets; correctness depends entirely on the `flag`-based address remapping in the `.c` file.
- Study notes: `orig_ddr_err_disable` and `orig_ddr_err_sbe` in `struct fsl_mc_pdata` explain how probe/remove preserve firmware-programmed controller state.
