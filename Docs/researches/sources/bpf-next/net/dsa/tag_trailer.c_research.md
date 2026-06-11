# Research: sources/bpf-next/net/dsa/tag_trailer.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_trailer.c`
Purpose: generic 4-byte trailer tagger.

Important symbols/configuration: TX appends fixed bytes `0x80`, port mask, `0x10`, `0x00`; RX linearizes, validates the trailer pattern, extracts source port from low 3 bits, trims, and resolves user device.

Dependencies/integration: trailer-based DSA driver with `needed_tailroom = 4`.

Risks: no explicit offload mark is set on RX; strict magic-byte validation means any format drift causes silent drops.

Study notes: extremely small baseline trailer implementation.
