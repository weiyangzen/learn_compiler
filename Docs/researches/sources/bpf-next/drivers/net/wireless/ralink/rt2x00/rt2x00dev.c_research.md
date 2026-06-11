# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00dev.c

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00dev.c`
- Purpose: generic device lifecycle, HW registration, RX/TX completion processing, suspend/resume, work setup, queue/core component orchestration, and mac80211-visible hardware provisioning.
- Important symbols: `rt2x00lib_enable_radio/disable_radio`, `rt2x00lib_beacondone`, `rt2x00lib_pretbtt`, `rt2x00lib_txdone*`, `rt2x00lib_rxdone`, supported rate table, `rt2x00lib_probe_dev/remove_dev`, `rt2x00lib_suspend/resume`.
- Dependencies: almost every RT2X00 subsystem: queues, firmware, link tuner, LEDs, debugfs, rfkill, mac80211, timers, tasklets, BAR tracking, and per-driver ops.
- Integration role: this is the central core implementation behind all bus/chip frontends; frontends mostly provide ops tables and transport specifics while this file owns lifecycle and mac80211 interaction.
- Risks: RX/TX paths manipulate skb layout, DMA mappings, status propagation, BAR matching, power-save reactions, and queue indices; bugs here affect all transports. Probe/remove and suspend/resume ordering is complex and relies on state bits to avoid use-after-free or double stop/start.
- Study notes: `rt2x00lib_probe_dev` is the top-down initialization map. `rt2x00lib_rxdone` and `rt2x00lib_txdone` are the key shared data-path completions.
