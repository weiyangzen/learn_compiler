# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922d_rfk.c

Source group: `group-002908-42156efdf649`
Grouped report: `Docs/researches/groups/group-002908-42156efdf649_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922d_rfk.c`
This file implements RTL8922D RFK/RF-side control, including an exported NCTL post table, TSSI continuous-mode toggles, RF channel programming, synth selection for MLO/DBCC, channel lookup-table reload, and LCK thermal tracking. Important symbols are `rtw8922d_nctl_post_defs_tbl`, `rtw8922d_rfk_mlo_ctrl`, `rtw8922d_rfk_hw_init`, `rtw8922d_tssi_cont_en_phyidx`, and `rtw8922d_lck_track`; it depends on RF register v3 access and common RFK helpers. Main risks are statefulness and timing: synth switching, KTBL selection, and LCK retriggering all depend on preserved per-path state and fixed delays/polls.
