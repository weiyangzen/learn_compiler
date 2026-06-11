# Research: sources/bpf-next/tools/iio/iio_event_monitor.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/iio/iio_event_monitor.c`
- Listens for IIO events and pretty-prints decoded event metadata. It can auto-enable all available sysfs event knobs, opens the device char node, requests an event fd via `IIO_GET_EVENT_FD_IOCTL`, then reads `struct iio_event_data`.
- Important symbols: the static lookup tables for channel type/modifier/event/direction names, `event_is_known()`, `print_event()`, and `enable_events()`. Dependencies are `iio_utils.h`, `/sys/bus/iio/devices/.../events`, and the IIO events/types UAPI.
- Risks/study notes: `event_is_known()` is deliberately defensive and rejects unknown enum values before formatting. Auto-enable mode mutates sysfs state and then tries to restore it on exit.
