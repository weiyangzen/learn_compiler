# Research: sources/bpf-next/include/uapi/sound/asequencer.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/sound/asequencer.h`
- Purpose: Large ALSA sequencer UAPI defining event types, event payload unions, client/port/queue/query structures, subscription models, and sequencer ioctls.
- Important symbols/config: exhaustive `SNDRV_SEQ_EVENT_*` namespace; event mode flags (`SNDRV_SEQ_TIME_*`, `SNDRV_SEQ_EVENT_LENGTH_*`, `SNDRV_SEQ_PRIORITY_*`, `SNDRV_SEQ_EVENT_UMP`); core wire structs `snd_seq_event`, `snd_seq_ump_event`, `snd_seq_addr`, `snd_seq_port_info`, `snd_seq_client_info`, queue structs, subscription/query structs; ioctl block `SNDRV_SEQ_IOCTL_*`.
- Dependencies: includes `<sound/asound.h>`, so it builds on ALSA base types, timer IDs, protocol-version helpers, and ioctl macros.
- Integration role: primary userspace ABI for ALSA sequencer devices: MIDI/sequencing event transport, queue timing, client/port discovery, subscriptions, and newer UMP-related controls.
- Risks: ABI mixes fixed structs, packed structs, unions, bitflags, and raw pointers (`snd_seq_ev_ext.ptr`, `snd_seq_ev_quote.event`, `snd_seq_port_info.kernel` reserved NULL), so 32/64-bit compatibility matters. Many fields are reserved for future use and should be zeroed. Event type implies payload interpretation; mismatches are easy to create.
- Study notes: break the file into domains: event taxonomy, common event container, client/port metadata, queue/timer control, subscription/query, then ioctl definitions. UMP additions are visible but incremental rather than a separate ABI.
