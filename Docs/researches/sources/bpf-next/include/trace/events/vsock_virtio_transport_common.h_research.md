# Research: sources/bpf-next/include/trace/events/vsock_virtio_transport_common.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/vsock_virtio_transport_common.h`
- Purpose: traces virtio-vsock packet allocation and receive paths.
- Important symbols/config: exports vsock `type` and `op` enums with `TRACE_DEFINE_ENUM`; `virtio_transport_alloc_pkt` additionally reports zerocopy status; `TRACE_INCLUDE_FILE` is explicitly overridden for nonstandard header naming.
- Dependencies/integration: designed for virtio-vsock transport implementations and user-space trace decoders that need symbolic packet metadata.
- Risks/study notes: unlike many network traces, payload data is not captured; only header/control-plane fields are visible.
