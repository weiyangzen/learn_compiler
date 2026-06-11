# Research: sources/bpf-next/net/wireless/michael-mic.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/michael-mic.c`
- Purpose: TKIP Michael MIC implementation.
- Important symbols: internal state `struct michael_mic_ctx`, block mixer `michael_block()`, pseudo-header setup `michael_mic_hdr()`, exported `michael_mic()`.
- Dependencies: IEEE 802.11 header helpers for DA/SA/TID extraction, rotate/unaligned access helpers.
- Integration role: provides the MIC primitive used by wireless security code for TKIP frames.
- Risks: cryptographic code is compact but brittle; byte order, pseudo-header composition, and padding (`0x5a` then zeros) must match spec exactly. This is legacy security functionality, not modern crypto.
- Study notes: the function processes 32-bit little-endian blocks and appends two final blocks after padding.
