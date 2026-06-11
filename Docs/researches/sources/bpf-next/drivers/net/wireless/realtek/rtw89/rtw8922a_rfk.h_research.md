# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922a_rfk.h

Source group: `group-002908-42156efdf649`
Grouped report: `Docs/researches/groups/group-002908-42156efdf649_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922a_rfk.h`
Header exposes the small RFK surface used by the 8922A chip file: TSSI continuous mode toggle, RF channel setting, RFK hardware init, and pre/post channel RF hooks. Its dependency is just `core.h`, but semantically it couples `rtw8922a.c` to `rtw8922a_rfk.c`. Risk is low, limited to signature drift between declaration and implementation.
