# Research: sources/bpf-next/arch/sparc/lib/ashrdi3.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/ashrdi3.S`
Implements `__ashrdi3`, arithmetic right shift for 64-bit values on 32-bit SPARC calling conventions. It handles the cross-32-bit case separately, preserving sign extension in the high word. This is compiler support code with little external dependency beyond exported ABI.
