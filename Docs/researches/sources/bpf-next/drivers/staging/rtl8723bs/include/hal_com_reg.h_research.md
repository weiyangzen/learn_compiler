# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_com_reg.h

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_com_reg.h`
- Purpose: common MAC/SDIO register map plus bit definitions, queue/page macros, interrupt bits, and receive/transmit control masks.
- Important symbols: `REG_*` addresses, `RCR_*`, `TX_SELE_*`, `SDIO_REG_*`, `SDIO_HISR_*`, `MASK_SDIO_HISR_CLEAR`, `RF_*`/power/control bits.
- Dependencies/integration: foundational for almost every visible source file; all register programming is expressed through these macros.
- Risks/study notes: very broad header with mixed MAC, PHY-adjacent, and SDIO-local definitions; naming reflects historical 8192C/8723 reuse, so semantic drift is possible.
