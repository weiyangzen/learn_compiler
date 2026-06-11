# Research: sources/bpf-next/include/linux/virtio_net.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/virtio_net.h`
Purpose: helpers for translating between `virtio_net_hdr` wire metadata and Linux skb offload state. Important symbols: proto matching/setters, `virtio_net_hdr_to_skb`, `virtio_net_hdr_from_skb`, tunnel-aware variants, checksum-offload validator, header-length helpers. Dependencies: networking headers, UAPI virtio_net. Integration role: shared logic for virtio-net frontends/backends implementing GSO/CSUM/tunnel offload semantics. Risks: validation is strict and many malformed combinations return `-EINVAL`; checksum offsets, tunnel offsets, and GSO types must line up exactly with skb state; endianness parameter matters for legacy paths. Study notes: tunnel-aware helpers handle nested headers and negotiated tunnel checksum support separately from normal GSO.
