# Research: sources/bpf-next/sound/pci/asihpi/hpi.h

Source group: `group-004235-3f5d1b3fe6c2`
Grouped report: `Docs/researches/groups/group-004235-3f5d1b3fe6c2_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpi.h`
- Public HPI API/ABI header for AudioScience adapters. It defines the wire-level/object-model vocabulary consumed by `asihpi.c` and the rest of the HPI support objects.
- Important content is mostly enums and prototypes: `HPI_FORMATS`, `HPI_STREAM_STATES`, source/destination node enums, `HPI_CONTROLS`, adapter properties/modes, sample-clock sources, tuner bands, channel modes, and the global `HPI_ERROR_CODES`.
- ABI-relevant structs are packed and small: `struct hpi_format`, `struct hpi_anc_frame`, and `struct hpi_async_event`. Constants such as `HPI_UNITS_PER_dB`, `HPI_MAX_STREAMS`, `HPI_MAX_CHANNELS`, and `HPI_MAX_ANC_BYTES_PER_FRAME` shape buffer sizing and mixer value conversion in the driver.
- Integration role: `asihpi.c` uses these numeric enums directly to map HPI formats to ALSA formats, construct mixer names, enumerate sample-clock sources, interpret error codes, and query stream/control capabilities. The comments also act as the functional spec for many control semantics.
- Risks/study notes: the enum values are effectively ABI and are cross-checked by code comments that warn other tables/headers must be updated together. Several aliases and legacy names are preserved for compatibility. If studying the driver, start here for the meaning of control/node/property IDs before reading the dynamic control creation logic in `asihpi.c`.
