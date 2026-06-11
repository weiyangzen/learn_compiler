# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/Hal8192CPhyReg.h

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/Hal8192CPhyReg.h`
- Purpose: BB/RF register map and bitmask catalog used by PHY/RF code.
- Important symbols: page-8/page-9/page-A/page-C/page-D/page-E register offsets, `RF_CHNLBW`, `bLSSIReadAddress`, `bLSSIReadBackData`, `bMaskByte*`, `bMaskDWord`, `bCCKSideBand`.
- Dependencies/integration: consumed directly by `rtl8723b_phycfg.c` and `rtl8723b_rf6052.c`.
- Risks/study notes: the file is legacy-named for 8192C but clearly reused for 8723B; comments are partly stale, so code meaning should be trusted more than header prose.
