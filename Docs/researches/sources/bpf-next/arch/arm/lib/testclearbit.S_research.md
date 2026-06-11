# Research: sources/bpf-next/arch/arm/lib/testclearbit.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/testclearbit.S`
Instantiates `_test_and_clear_bit` plus `_sync_test_and_clear_bit` on ARMv6+, using conditional `bicne/strne` so the store only happens if the bit was previously set. This conditional-store optimization is the noteworthy detail.
