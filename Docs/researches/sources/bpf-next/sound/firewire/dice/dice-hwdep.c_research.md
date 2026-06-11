# Research: sources/bpf-next/sound/firewire/dice/dice-hwdep.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-hwdep.c`
Purpose: DICE hwdep userspace interface for device info, lock status, and DICE async notifications.

Important symbols/configuration: `hwdep_read()` multiplexes `SNDRV_FIREWIRE_EVENT_LOCK_STATUS` and `SNDRV_FIREWIRE_EVENT_DICE_NOTIFICATION`, plus `snd_dice_create_hwdep()`. Dependencies/integration: fed by `notification_bits` set from transaction-layer callback and by stream lock helpers. Risks/study notes: event coalescing is lossy by design because notification bits are ORed and then cleared on read.
