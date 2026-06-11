# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/HalPwrSeqCmd.h

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/HalPwrSeqCmd.h`
- Purpose: defines the small power-sequence command DSL used by `HalPwrSeqCmdParsing`.
- Important symbols: `PWR_CMD_*`, `PWR_BASEADDR_*`, interface/fab/cut masks, `struct wlan_pwr_cfg`, `HalPwrSeqCmdParsing`.
- Dependencies/integration: `sdio_halinit.c` uses this API to execute `rtl8723B_card_enable_flow`, `rtl8723B_enter_lps_flow`, and `rtl8723B_card_disable_flow`.
- Risks/study notes: the command struct uses C bitfields for several packed nibbles, so layout is compiler-defined; that is usually acceptable inside the kernel build but is still ABI-sensitive.
