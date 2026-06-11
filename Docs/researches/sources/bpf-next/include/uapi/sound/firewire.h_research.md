# Research: sources/bpf-next/include/uapi/sound/firewire.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/sound/firewire.h`
- Purpose: ALSA FireWire hwdep UAPI for device info, driver locking, event reads, and several family-specific status/meter/parameter ioctls.
- Important symbols/config: event type constants `SNDRV_FIREWIRE_EVENT_*`; unionized event payloads (`snd_firewire_event_*`, `union snd_firewire_event`); device info/lock ioctls `SNDRV_FIREWIRE_IOCTL_*`; device type constants `SNDRV_FIREWIRE_TYPE_*`; MOTU/TASCAM/DICE/Fireface-specific meter and parameter structs.
- Dependencies: `<linux/ioctl.h>` and `<linux/types.h>`.
- Integration role: generic FireWire hwdep/event ABI with vendor-family extensions embedded in the same header, supporting control apps for multiple driver families.
- Risks: many event/parameter payloads are variable-length flexible arrays; interpretation is entirely type-specific. Some fields are explicitly big-endian (`__be32`) inside otherwise host-endian wrappers. The lock ioctl affects streaming behavior and can fail with `-EBUSY`.
- Study notes: separate the truly generic layer (`get_info`, lock/unlock, common event union) from family-specific payloads. MOTU has two distinct DSP control models here: register-driven and command-driven.
