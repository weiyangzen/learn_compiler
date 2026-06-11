# Research: sources/bpf-next/include/linux/virtio_features.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/virtio_features.h`
Purpose: compact feature-bitset helpers for virtio’s 128-bit feature space. Important symbols: size/bit macros, `VIRTIO_DECLARE_FEATURES`, checked test/set/clear/zero/copy/equality helpers. Dependencies: bits/bug/string helpers. Integration role: reusable storage and manipulation primitives for feature negotiation across virtio core, transports, and devices. Risks: bit bounds are compile-time/build-time checked when constant and runtime-warned otherwise; helper space is currently fixed at two `u64`s. Study notes: `VIRTIO_U64`/`VIRTIO_BIT` split feature numbers into word and bit positions cleanly.
