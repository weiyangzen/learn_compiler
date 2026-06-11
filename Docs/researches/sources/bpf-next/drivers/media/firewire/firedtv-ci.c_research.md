# Research: sources/bpf-next/drivers/media/firewire/firedtv-ci.c

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/firewire/firedtv-ci.c`
- Purpose: Conditional Access userspace interface for FireDTV, translating DVB CA ioctls into AV/C CA commands.
- Important symbols: `fdtv_ca_ioctl()` dispatches `CA_RESET`, `CA_GET_CAP`, `CA_GET_SLOT_INFO`, `CA_GET_MSG`, `CA_SEND_MSG`; helpers parse/send EN50221 tags like `APP_INFO_ENQUIRY`, `CA_INFO_ENQUIRY`, `CA_PMT`, `ENTER_MENU`; `fdtv_ca_register()` exposes the CA device.
- Dependencies: DVB CA core, `firedtv_tuner_status`, AV/C helpers from `firedtv-avc.c`.
- Integration role: optional CA device layered on top of the same FireWire tuner status/command channel.
- Risks: message handling is command-memory based (`ca_last_command`) and not obviously concurrency-safe; PMT parsing trusts on-wire lengths after only bounded checks; `poll` always reports readable; error mapping is coarse.
- Study notes: CA readiness is inferred from tuner-status bits, not from a separate CA state machine.
