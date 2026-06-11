# Research: sources/bpf-next/include/uapi/linux/iio/types.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/iio/types.h`
- Purpose: enumerates IIO channel types, modifiers, event types, and event directions.
- Important symbols: `enum iio_chan_type`, `iio_modifier`, `iio_event_type`, `iio_event_direction`.
- Dependencies/integration: semantic vocabulary used by IIO sysfs, event IDs, and userspace decoding.
- Risks: enum numeric values are ABI; adding entries only at the end preserves stability. No string mapping here, so userspace typically needs parallel tables.
- Study notes: useful as the namespace backing `iio/events.h` bit extraction results.
