# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/pwrseq.h

Source group: `group-002863-c2788b5b38cc`
Grouped report: `Docs/researches/groups/group-002863-c2788b5b38cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/pwrseq.h`
- Purpose: macro DSL defining the RTL8188EE hardware power-transition sequences and their expected step counts.
- Important symbols/configuration: transition-step count macros, large transition macros like `RTL8188EE_TRANS_CARDEMU_TO_ACT`, `RTL8188EE_TRANS_ACT_TO_LPS`, `RTL8188EE_TRANS_LPS_TO_ACT`, `RTL8188EE_TRANS_END`, extern declarations for all flow arrays, and flow aliases such as `RTL8188EE_NIC_PWR_ON_FLOW`.
- Dependencies: depends on `pwrseqcmd.h` command encoding (`PWR_CMD_WRITE`, `PWR_CMD_POLLING`, `PWR_BASEADDR_*`, masks, delays) and is consumed via `pwrseq.c` + `rtl_hal_pwrseqcmdparsing()`.
- Integration role: this is the chip’s declarative power-state program used by init, shutdown, suspend/resume, and firmware low-power entry/exit paths in `hw.c`.
- Risks: extremely hardware-specific magic offsets and masks with dense inline comments; header guard/comment naming still references `RTL8723E`, showing copy-forward maintenance. Any edit here has cross-state impact because the same macros underpin all lifecycle flows.
- Study notes: treat this as firmware-like data, not ordinary C logic. The comments beside each tuple are the main aid for understanding what each register write/poll step is trying to accomplish.
