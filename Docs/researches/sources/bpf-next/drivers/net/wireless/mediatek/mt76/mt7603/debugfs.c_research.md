# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/debugfs.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/debugfs.c`
Purpose: MT7603-specific debugfs surface for reset causes, radio sensitivity/false-CCA, EDCCA toggle, queue dump, and AMPDU histogram stats. It is operator/debug tooling, not datapath logic.

Important symbols/configuration: `mt7603_reset_read`, `mt7603_radio_read`, `mt7603_edcca_set/get`, `mt7603_ampdu_stat_show`, `mt7603_init_debugfs`. Dependencies: generic `mt76_register_debugfs`, `mt76_queues_read`, and device fields like `reset_cause`, `sensitivity`, `ed_monitor_enabled`.

Risks/study notes: writable knobs (`edcca`, `reset_test`, sensitivity controls) directly affect runtime behavior and watchdog paths; they are useful for fault injection and tuning but can perturb normal operation. The reset-cause table is sparse, so index meanings come from external enums not shown here.
