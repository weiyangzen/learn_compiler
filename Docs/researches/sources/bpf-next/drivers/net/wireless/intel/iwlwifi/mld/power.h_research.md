# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/power.h

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/power.h`
- Purpose: declaration header for device/MAC power control, beacon filtering, AP TX-power constraints, and direct TX-power setting.
- Integration role: provides the call surface for mac80211 power callbacks and other subsystems that need to reprogram beacon filtering or link power limits.
- Study notes: the API separation mirrors firmware command categories: device-wide power, per-MAC power table, per-link/AP power constraints, and generic TX-power reduction.
