# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/cmdresp.c

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/cmdresp.c`
- Purpose: handles firmware command responses and asynchronous firmware events.
- Important symbols: `lbs_process_command_response`, `lbs_process_event`, `lbs_mac_event_disconnected`.
- Dependencies: command subsystem state (`cur_cmd`, timers, PS state), cfg80211 notification helpers from `cfg.c`.
- Integration role: response-side half of the command engine; also converts firmware event codes into driver state transitions and cfg80211 notifications.
- Risks: strict command/sequence matching means any transport corruption or stale response is fatal to the current command. `lbs_mac_event_disconnected` sleeps for 1 second before reporting disconnect, which is deliberate but unusual in event handling.
- Study notes: PS state machine is split between command replies and event codes (`PS_SLEEP`, `PS_AWAKE`, `HOST_AWAKE`, `DEEP_SLEEP_AWAKE`).
