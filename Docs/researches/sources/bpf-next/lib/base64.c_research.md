# Research: sources/bpf-next/lib/base64.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/base64.c`
- Purpose: shared Base64 codec supporting standard, URL-safe, and IMAP alphabets with optional padding.
- Important symbols: `base64_tables`, compile-time-generated `base64_rev_maps`, `base64_encode()`, `base64_decode()`.
- Dependencies/config: depends on `enum base64_variant` from `linux/base64.h`; exports GPL symbols.
- Integration role: reusable kernel-side binary/text codec for subsystems that need different Base64 alphabets without duplicating logic.
- Risks: variant index is used directly with no local bounds check; decode padding rules are strict and return `-1` on malformed input; comments on `padding` for decode are slightly misleading relative to behavior.
- Study notes: the reverse-map macro block is the notable implementation trick; decode validates by propagating `-1` through packed arithmetic and bit tests.
