# Research: sources/bpf-next/arch/arm/lib/ashrdi3.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/ashrdi3.S`
Implements arithmetic right shift for 64-bit values in `__ashrdi3` and `__aeabi_lasr`, again with endian-dependent low/high register aliases. It preserves sign in the high word using `asr` and reconstructs the low word from cross-lane bits when shift `< 32`; this is compiler ABI support code.
