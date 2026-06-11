# Research: sources/bpf-next/arch/x86/lib/memset_64.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/memset_64.S`
64-bit `__memset`/`memset` with FSRS-based fast-string alternative and a manual fallback `memset_orig`. The fallback expands the fill byte to a 64-bit pattern, handles alignment, writes 64-byte and 8-byte loops, then byte tails. Dependencies are `ALTERNATIVE` and `X86_FEATURE_FSRS`. Study note: the fallback’s unaligned-start logic writes an initial 8-byte unaligned store, then realigns and continues.
