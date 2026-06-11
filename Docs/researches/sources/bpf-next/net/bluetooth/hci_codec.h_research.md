# Research: sources/bpf-next/net/bluetooth/hci_codec.h

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/hci_codec.h`
- Purpose: Public declarations for codec discovery helpers.
- Important symbols: `hci_read_supported_codecs`, `hci_read_supported_codecs_v2`, `hci_codec_list_clear`.
- Dependencies: `struct hci_dev`, codec list type usage through caller-owned list heads.
- Integration role: Minimal interface layer for the codec-discovery implementation.
- Risks: None in the header itself; it exposes only lifecycle/discovery entry points.
- Study notes: `v2` support is separate rather than folded into one function, implying callers choose based on controller feature support elsewhere.
