# Research: sources/bpf-next/sound/soc/fsl/fsl_sai.h

Source group: `group-004354-abb774fee75a`
Grouped report: `Docs/researches/groups/group-004354-abb774fee75a_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_sai.h`
- Purpose: register definitions, bitfields, format masks, clock IDs, dataline constants, and private structs for the SAI driver.
- Important symbols/config:
  - `FSL_SAI_FORMATS` includes PCM plus DSD container formats.
  - Full register map, including timestamp/bit-counter registers and newer `MCTL/MDIV`.
  - Direction-generic macros such as `FSL_SAI_xCSR(tx, ofs)`, `FSL_SAI_xCRn(...)`, `FSL_SAI_xMR(tx)`.
  - `struct fsl_sai_soc_data` captures per-compatible capabilities and quirks.
  - `struct fsl_sai` is the driver’s state container: clocks, regmap, DMA params, sync mode, dataline configs, PM QoS, pinctrl, rate constraints.
- Dependencies:
  - ALSA dmaengine types, i.MX DMA peripheral config, kernel bit macros.
- Integration role:
  - Shared ABI between `fsl_sai.c` and any local helpers; all register programming in the C file depends on these masks/macros being correct.
- Risks:
  - `FAL_SAI_NUM_RATES` appears to be a typo in the macro name, though it is used consistently for the constraint array size.
  - `FSL_SAI_CR4_FCOMB_SHIFT` is defined as `BIT(26)` rather than a numeric shift value; current code uses `FSL_SAI_CR4_FCOMB_MASK/SOFT`, not the shift macro.
- Study notes:
  - The `TX`/`RX` constants are intentionally `1` and `0`, which makes the boolean indexing in the C file work.
