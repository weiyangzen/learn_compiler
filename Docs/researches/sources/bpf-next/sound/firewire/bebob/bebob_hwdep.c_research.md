# Research: sources/bpf-next/sound/firewire/bebob/bebob_hwdep.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/bebob/bebob_hwdep.c`
Purpose: exposes BeBoB hwdep userspace interface for device info and stream lock notifications.

Important symbols/configuration: `hwdep_read/poll/ioctl`, `hwdep_get_info()`, lock state machine (`dev_lock_count`, `dev_lock_changed`), and `snd_bebob_create_hwdep_device()`. Dependencies/integration: uses ALSA hwdep/firewire UAPI and BeBoB stream lock helpers; integrates with userspace tools wanting exclusive access. Risks/study notes: lock state uses negative value for userspace ownership and positive values for driver opens elsewhere; notification delivery is edge-triggered via `dev_lock_changed`.
