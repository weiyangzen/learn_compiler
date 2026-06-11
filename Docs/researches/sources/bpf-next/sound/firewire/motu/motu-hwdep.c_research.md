# Research: sources/bpf-next/sound/firewire/motu/motu-hwdep.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/motu/motu-hwdep.c`
- Purpose: MOTU hwdep interface for lock events, notification messages, and DSP meter/parameter ioctls.
- Important symbols/configuration: `hwdep_read()` emits one of three event kinds: lock status, `SNDRV_FIREWIRE_EVENT_MOTU_NOTIFICATION`, or register-DSP change batches. Ioctls include generic info/lock/unlock plus MOTU-specific meter/parameter fetches.
- Dependencies/integration: Relies on `motu->msg`, `dev_lock_changed`, hwdep waitqueue, and either register-DSP or command-DSP message parsers based on device spec flags.
- Risks: Event multiplexing means readers must understand multiple payload formats from a single read interface. DSP events are only supported when the spec flags advertise the corresponding parser.
- Study notes: Compared with Fireface hwdep, MOTU exposes richer DSP-oriented ioctl surfaces.
