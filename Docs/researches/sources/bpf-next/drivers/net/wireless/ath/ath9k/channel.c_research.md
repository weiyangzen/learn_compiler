# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/channel.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/channel.c`
Implements channel switching and, under `CONFIG_ATH9K_CHANNEL_CONTEXT`, the multi-channel/offchannel/NoA/P2P scheduling state machine. Core symbols are `ath_set_channel`, `ath_chanctx_event`, `ath_chanctx_set_next`, `ath_offchannel_next`, `ath9k_beacon_add_noa`, and the timers/workqueue around `sc->sched` and `sc->offchannel`; state enums drive transitions like `WAIT_FOR_BEACON`, `WAIT_FOR_TIMER`, and `SWITCH`. It depends on survey accounting, resets, beacon timing, mac80211 scan/ROC APIs, generic timers, queue stop/wake helpers, and chanctx lists. This file is high-risk because it mixes locks, timers, tasklets/work, TSF-based deadlines, power-save nullfunc traffic, and P2P NoA synthesis; the correctness surface is mostly temporal rather than algorithmic.
