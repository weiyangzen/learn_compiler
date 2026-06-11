# Research: sources/bpf-next/arch/x86/lib/bhi.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/bhi.S`
Defines a `.noinstr.text` array of tiny BHI/FineIBT argument-scrubbing stubs (`__bhi_args_0`..`__bhi_args_7`) plus `__bhi_args_end`. Under `CONFIG_FINEIBT_BHI`, each entry conditionally clears progressively more argument registers via `cmovne`, returns safely, and uses nearby `ud2` sites for control-flow patterns that fit short conditional branches. Dependencies are unwind hints and speculation/branch annotation macros from `nospec-branch.h`. Risk/study point: this is mitigation infrastructure, so layout/alignment comments matter; the exact 32-byte spacing and dual `#UD` placement are part of the design, not incidental.
