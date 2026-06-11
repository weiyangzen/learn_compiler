# Research: sources/bpf-next/include/uapi/linux/virtio_rtc.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_rtc.h`
Purpose: virtio RTC/time service wire format with read, capability, cross-timestamp, and alarm operations plus alarm notifications. Key symbols are request type namespaces (`READ`, `CFG`, `CLOCK_CAP`, `SET_ALARM`, etc.), common head/resp/notif headers, status codes, counter IDs, clock types, smearing flags, and union wrappers for requestq/responseq/alarmq. Depends on `linux/types.h`; integration role is structured request/response ABI for multi-clock virtual RTC devices. Risks: several fields intentionally mirror emerging shared conventions with `vmclock-abi`; clock/alarm semantics depend on precise message type matching and little-endian handling.
