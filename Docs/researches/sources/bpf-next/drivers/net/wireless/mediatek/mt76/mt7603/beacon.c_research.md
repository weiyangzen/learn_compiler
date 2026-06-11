# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/beacon.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/beacon.c`
Purpose: MT7603 beacon/CAB handling around TBTT. It refreshes hardware beacon queues, flushes prior CAB/beacon traffic, collects buffered multicast/broadcast frames from mac80211, and programs beacon timing/interrupt state.

Important symbols/configuration: `mt7603_pre_tbtt_tasklet`, `mt7603_update_beacon_iter`, `mt7603_add_buffered_bc`, `mt7603_beacon_set_timer`, `mt7603_mac_stuck_beacon_recovery`. Dependencies: mac80211 beacon/buffered-BC helpers, queue ops, `mt76_csa_check`/`mt76_csa_finish`.

Risks/study notes: beacon handling is highly timing-sensitive and uses tasklet + raw queue locks; watchdog state `beacon_check` can trigger recovery if beacon queue stops draining. CAB batching caps at 8 frames and manually manages MoreData bits per interface tail packet.
