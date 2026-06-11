# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922d_rfk.h

Source group: `group-002908-42156efdf649`
Grouped report: `Docs/researches/groups/group-002908-42156efdf649_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922d_rfk.h`
Header declares the 8922D RFK public surface and exports the NCTL post-definition table. The notable symbol beyond routine hooks is `rtw8922d_nctl_post_defs_tbl`, which allows the main chip descriptor to reference post-NCTL calibration data. Integration role is straightforward API exposure; risk is low except for declaration/definition mismatch.
