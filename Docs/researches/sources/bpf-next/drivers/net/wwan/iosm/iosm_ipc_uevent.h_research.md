# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_uevent.h

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_uevent.h`
- Purpose: defines exported event names, max event length, the queued-work container, and the send API.
- Important symbols/configuration: fixed strings like `UEVENT_MDM_READY`, `UEVENT_CRASH`, `UEVENT_MDM_TIMEOUT`; `MAX_UEVENT_LEN` is 64.
- Dependencies/integration: consumers supply a `struct device *` and one of the event strings or another short event token.
- Risks/study notes: ABI to userspace is string-based, so event spelling is effectively externally visible.
