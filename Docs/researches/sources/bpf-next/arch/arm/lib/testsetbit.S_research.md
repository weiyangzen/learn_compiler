# Research: sources/bpf-next/arch/arm/lib/testsetbit.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/testsetbit.S`
Instantiates `_test_and_set_bit` plus `_sync_test_and_set_bit` on ARMv6+, using `orreq/streq` so the word is only rewritten if the bit was previously clear. This is the assembly test-and-set-bit implementation.
