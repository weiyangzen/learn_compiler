# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00dump.h

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00dump.h`
- Purpose: userspace-visible binary frame-dump header and dump-type enum for debugfs packet capture.
- Important symbols: `enum rt2x00_dump_type`, `struct rt2x00dump_hdr`, `DUMP_HEADER_VERSION`.
- Dependencies: consumed by `rt2x00debug.c`; intended for external tooling as a stable exported format.
- Integration role: defines the ABI between kernel debugfs dump output and userland analyzers.
- Risks: comments explicitly require new fields to be appended only; changing layout or semantics would break older readers.
- Study notes: the dump stream always prefixes raw descriptor and 802.11 frame bytes with this header, not a textual format.
