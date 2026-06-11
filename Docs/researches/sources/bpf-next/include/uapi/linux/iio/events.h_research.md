# Research: sources/bpf-next/include/uapi/linux/iio/events.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/iio/events.h`
- Purpose: Industrial I/O event delivery ABI.
- Important symbols: `struct iio_event_data`, `IIO_GET_EVENT_FD_IOCTL`, event-code extraction macros such as `IIO_EVENT_CODE_EXTRACT_TYPE`, `...DIR`, `...CHAN_TYPE`, `...MODIFIER`.
- Dependencies/integration: depends on `linux/ioctl.h` and `linux/types.h`; paired with type enums in `iio/types.h`.
- Risks: extraction macros encode bitfield conventions rather than type-safe accessors; callers must know which event-type layout applies.
- Study notes: this header is about transport/decoding of packed event IDs, not sensor-type taxonomy.
