# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922a_rfk.c

Source group: `group-002908-42156efdf649`
Grouped report: `Docs/researches/groups/group-002908-42156efdf649_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922a_rfk.c`
This file holds RTL8922A RF-calibration and RF-side channel-switch helpers. Key symbols are `rtw8922a_tssi_cont_en_phyidx`, `rtw8922a_set_channel_rf`, `rtw8922a_rfk_hw_init`, pre/post set-channel RF hooks, synth-power control (`rtw8922a_set_syn01*`), and channel-table reload logic for DBCC/MLO. It depends on generic RFK orchestration in core PHY code plus RF register access; study it alongside `rtw8922a.c` because the BB/MAC path and RF path split across files, and note the risk around dual-path synchronization/state caching (`rfk_mcc`, table selection, synth on/off sequencing).
