# Research: sources/bpf-next/arch/arm/mm/abort-ev5t.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/abort-ev5t.S`
Implements `v5t_early_abort` for ARMv5T, adding Thumb handling and explicit `LDRD` detection via `teq_ldrd` because bit 20 is misleading for that load. Important symbols are `teq_ldrd`, `uaccess_disable`, and the FSR bit-11 rewrite for write detection. It integrates as the `CPU_ABRT_EV5T` backend for early abort classification before generic fault processing. Risk/study note: the handler special-cases only known encoding anomalies; any missed instruction-class quirk would misclassify access type and affect signal/fixup behavior.
