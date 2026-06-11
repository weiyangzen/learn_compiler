# Research: sources/bpf-next/sound/soc/fsl/fsl_ssi.h

Source group: `group-004354-abb774fee75a`
Grouped report: `Docs/researches/groups/group-004354-abb774fee75a_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_ssi.h`
- Purpose: SSI register map, bitfield macros, debugfs-facing debug structs, and helper declarations for the SSI driver.
- Important symbols/config:
  - Full register layout for core SSI, FIFO control, option register, and AC97-specific registers.
  - `SSI_SCR_*`, `SSI_SIER_*`, `SSI_STCR_*`, `SSI_SRCR_*`, `SSI_SxCCR_*`, `SSI_SFCSR_*`, `SSI_SOR_*`, `SSI_SACNT_*` drive nearly all programming in `fsl_ssi.c`.
  - Conditional `CONFIG_DEBUG_FS` section defines `struct fsl_ssi_dbg` and no-op stubs when debugfs is absent.
- Dependencies:
  - Kernel debugfs types and generic `struct device`.
- Integration role:
  - Shared hardware/ABI definition layer for `fsl_ssi.c` and `fsl_ssi_dbg.c`.
- Risks:
  - Several macros encode register fields as packed arithmetic rather than typed helpers; invalid caller inputs can silently produce bad register values.
  - The header mixes generic SSI and AC97-specific programming details, so consumers must know which mode they are in.
- Study notes:
  - `REG_SSI_SxCR/SxCCR/SxMSK` and `SSI_SOR_xX_CLR(tx)` are heavily used to share TX/RX logic.
