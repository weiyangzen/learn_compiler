# Research: sources/bpf-next/arch/arm/lib/testchangebit.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/testchangebit.S`
Instantiates `_test_and_change_bit` and, on ARMv6+, `_sync_test_and_change_bit` from `bitops.h`. The sync variant uses stronger barrier semantics; these feed the generic atomic bitops API.
