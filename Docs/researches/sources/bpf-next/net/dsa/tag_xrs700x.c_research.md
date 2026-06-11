# Research: sources/bpf-next/net/dsa/tag_xrs700x.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_xrs700x.c`
Purpose: one-byte trailer tagger for XRS700x switches.

Important symbols/configuration: TX appends destination port mask byte; RX reads the trailer byte, derives source port from first set bit via `ffs() - 1`, trims it, and marks frame as already forwarded by hardware.

Dependencies/integration: pure tail-tag flow using `dsa_conduit_find_user()`.

Risks: source-port decode assumes exactly one bit set; malformed/multi-bit trailers pick the least significant set bit rather than rejecting.

Study notes: minimal implementation but with a non-obvious `ffs()` semantic.
