# Research: sources/bpf-next/arch/arm/mm/abort-ev5tj.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/abort-ev5tj.S`
`v5tj_early_abort` is the ARMv5TEJ/Jazelle-aware variant: it clears FSR bits first, skips instruction classification entirely if `PSR_J_BIT` is set, otherwise reuses Thumb and `LDRD` handling before entering `do_DataAbort`. Important symbols are `PSR_J_BIT`, `do_thumb_abort`, and `teq_ldrd`. It sits on the same integration path as other early-abort stubs but preserves Jazelle behavior differences. Risk/study note: Jazelle faults are intentionally under-decoded here, so downstream code must tolerate less precise read/write attribution for Java-state aborts.
