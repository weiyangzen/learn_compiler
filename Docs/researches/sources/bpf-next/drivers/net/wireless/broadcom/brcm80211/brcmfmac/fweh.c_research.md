# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fweh.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fweh.c`
- Purpose: firmware event queueing, mapping, worker-based dispatch, interface-event special handling, and event-mask activation.
- Important symbols: `struct brcmf_fweh_queue_item` stores copied event packets for deferred processing; `brcmf_fweh_attach()/detach()` allocate per-driver event state; `brcmf_fweh_register()/unregister()` manage handlers; `brcmf_fweh_process_event()` validates and enqueues raw firmware events; `brcmf_fweh_activate_events()` builds and pushes the mask.
- Dependencies: cfg80211, protocol layer, bus layer, vendor fwvid hooks for event-code remapping and activation overrides, and `core.c` interface management.
- Integration role: central asynchronous event dispatcher between firmware transport RX paths and higher-level state machines.
- Risks/study notes: IF events are treated specially and may create/remove interfaces before ordinary handler dispatch. Handler lookup is done on firmware event indices after optional mapping, so vendor-provided `num_event_codes` and mapping tables must be consistent.
