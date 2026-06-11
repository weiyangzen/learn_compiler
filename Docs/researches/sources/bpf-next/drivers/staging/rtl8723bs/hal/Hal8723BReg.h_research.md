# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/Hal8723BReg.h

Source group: `group-003345-23e865ec4fcd`
Grouped report: `Docs/researches/groups/group-003345-23e865ec4fcd_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/Hal8723BReg.h`
- Purpose: small register-definition header for 8723B MAC/TXDMA/protocol/EDCA/WMAC blocks.
- Important symbols: `REG_FWHW_TXQ_CTRL_8723B`, `REG_ARFR0_8723B`, `REG_AMPDU_MAX_TIME_8723B`, `REG_AMPDU_MAX_LENGTH_8723B`, `REG_MAX_AGGR_NUM_8723B`, `REG_PIFS_8723B`, `REG_TRXPTCL_CTL_8723B`, and related constants.
- Dependencies/config: consumed by HAL/coexist code as named register offsets instead of raw literals; the file has a standard include guard.
- Integration role: register map fragment used when tuning AMPDU, queue control, and WMAC behavior. It complements code that still writes raw addresses directly.
- Risks: coverage is partial and inconsistent with implementation style; some nearby C code still hardcodes addresses like `0x456` instead of using these defines, which increases drift risk.
- Study notes: `REG_AMPDU_MAX_TIME_8723B` matches the coexist code’s writes to `0x456`, so this header helps decode those magic register accesses.
