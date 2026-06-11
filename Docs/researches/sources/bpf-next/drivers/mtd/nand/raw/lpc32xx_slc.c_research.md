# Research: sources/bpf-next/drivers/mtd/nand/raw/lpc32xx_slc.c

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/lpc32xx_slc.c`
- Purpose: LPC32xx SLC NAND driver with syndrome-style hardware ECC support and DMA-assisted transfers.
- Important symbols: `lpc32xx_nand_setup()` programs SLC timing; `lpc32xx_xfer()` is the central DMA+ECC transfer routine for whole data areas; `lpc32xx_nand_read_page_syndrome()` / `...write_page_syndrome()` combine DMA data transfer with OOB ECC extraction/injection; `lpc32xx_slc_ecc_copy()` converts controller ECC words into NAND-stored 3-byte Hamming codes.
- ECC/configuration: on-host ECC only, fixed at 256-byte steps, strength 1, 3 ECC bytes per step, placement `NAND_ECC_PLACEMENT_INTERLEAVED`; small-page devices get a special OOB layout and custom BBT descriptors to avoid ECC overlap.
- Dependencies: DT timing properties (`nxp,wdr-clks`, `nxp,wwidth`, etc.), clock, optional WP GPIO, DMA channel `rx-tx` or platform-data fallback filter, and legacy raw NAND hooks.
- Integration role: provides the SLC counterpart to the LPC32xx MLC driver; unlike the MLC block it performs syndrome correction in software using controller-generated ECC bytes and `rawnand_sw_hamming_correct`.
- Risks: no interrupt-driven readiness path is used here; DMA setup/config is repeated during transfers, and completion timeouts are not deeply validated. The driver allocates a fixed 4 KiB data buffer plus ECC workspace, so huge-page assumptions deserve attention when studying supported geometries.
- Study notes: this file is a hybrid design: hardware computes syndrome/ECC, but correction uses generic software Hamming logic after converting the controller’s ECC format.
