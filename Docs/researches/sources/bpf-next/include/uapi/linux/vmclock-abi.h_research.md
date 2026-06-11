# Research: sources/bpf-next/include/uapi/linux/vmclock-abi.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/vmclock-abi.h`
Purpose: shared-memory ABI for exposing live-migration-aware clock state to guests/userspace. Important symbols are `struct vmclock_abi`, magic/version, counter/time type enums aligned with virtio-rtc naming, seqcount-protected dynamic fields, disruption markers, flags for validity/error/monotonicity/notification, leap metadata, counter-period calibration, absolute time, and VM generation counter. Depends on `linux/types.h`; integration role is a vDSO-like host/guest timing contract. Risks: readers must implement seqcount-style sampling correctly, and fields mix constant region metadata with frequently updated state.
