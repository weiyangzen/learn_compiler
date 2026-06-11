# Research: sources/bpf-next/include/linux/virtio_byteorder.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/virtio_byteorder.h`
Purpose: endian conversion helpers for virtio wire types. Important symbols: `virtio_legacy_is_little_endian()`, `__virtio{16,32,64}_to_cpu`, `__cpu_to_virtio{16,32,64}`. Dependencies: virtio UAPI typedefs. Integration role: provides transport/legacy-aware conversions between CPU values and abstract virtio integer types. Risks: callers must supply correct `little_endian` mode; legacy devices may differ from modern virtio’s always-little-endian assumption. Study notes: this header is low-level; higher-level helpers in `virtio_config.h` wrap it with device feature checks.
