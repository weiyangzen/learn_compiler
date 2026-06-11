# Research: sources/bpf-next/include/linux/rpmsg/byteorder.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rpmsg/byteorder.h`
Purpose: endian conversion helpers for rpmsg’s transport-defined integer wrappers. Important symbols: `rpmsg_is_little_endian()`, `__rpmsg16_to_cpu`, `__cpu_to_rpmsg16`, and 32/64-bit variants.
Dependencies/integration: used by rpmsg core and protocol headers, wrapping `__rpmsg*` types from UAPI. Risks/study notes: transport endianness can differ from host endianness, so code must use these helpers instead of raw casts.
