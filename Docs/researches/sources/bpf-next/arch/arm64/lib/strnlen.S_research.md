# Research: sources/bpf-next/arch/arm64/lib/strnlen.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/strnlen.S`
Word-at-a-time bounded string length routine. It handles aligned and misaligned starts, computes word-count bounds without overflow, and returns `min(found_nul, limit)`. Dependencies are the standard NUL-detection bithacks; study note: this file is a good smaller companion to `strlen.S` because it keeps the same detection logic with simpler bulk flow.
