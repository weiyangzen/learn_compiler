# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPwrSeqCmd.c

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPwrSeqCmd.c`
- Purpose: generic power-sequence command interpreter for Realtek WLAN power-up/down scripts.
- Important symbols/config: `HalPwrSeqCmdParsing()` processes `struct wlan_pwr_cfg` entries until `PWR_CMD_END`; supports `READ`, `WRITE`, `POLLING`, `DELAY`; honors cut/fab/interface masks; special-cases SDIO local register accesses via CMD52 helpers.
- Dependencies: `drv_types.h`, `HalPwrSeqCmd.h`, `rtw_read8`/`rtw_write8`, `SdioLocalCmd52Read1Byte`/`Write1Byte`, and `GET_PWR_CFG_*` macros.
- Integration role: reusable executor for declarative power-sequence arrays, likely used during chip power state transitions.
- Risks: polling uses a fixed `maxPollingCnt` and 10us backoff; failure just returns `false`; parser assumes well-formed terminated arrays and loops forever otherwise.
- Study notes: this file is logic-heavy but conceptually simple; the complexity lives in external power-sequence tables, not shown here.
