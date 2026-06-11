# Research: sources/bpf-next/include/linux/bcma/bcma_driver_gmac_cmn.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcma/bcma_driver_gmac_cmn.h`
- Purpose: register definitions and minimal state for the BCMA GMAC common core.
- Important symbols: PHY access/PHY control register definitions, CFP/TCAM/UDF register ranges, `struct bcma_drv_gmac_cmn` with `phy_mutex`, and thin register-access macros.
- Dependencies: `linux/types.h`; expects BCMA core accessors from the surrounding BCMA headers.
- Integration role: shared low-level support for Ethernet MAC/PHY configuration across Broadcom SoCs that expose a GMAC common block on BCMA.
- Risks: the comment on `phy_mutex` is the critical usage rule: accesses to `BCMA_GMAC_CMN_PHY_ACCESS` and `_PHY_CTL` must be serialized.
- Study notes: mostly register constants. The `phy_mutex` indicates concurrency at the PHY management interface is a real concern.
