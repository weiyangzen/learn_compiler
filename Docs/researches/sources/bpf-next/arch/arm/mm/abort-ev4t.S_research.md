# Research: sources/bpf-next/arch/arm/mm/abort-ev4t.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/abort-ev4t.S`
`v4t_early_abort` extends the v4 handler with Thumb-awareness using `do_thumb_abort` from `abort-macro.S`; if not Thumb, it falls back to ARM instruction decode and rewrites FSR write state. Important symbols are `do_thumb_abort`, `v4t_early_abort`, and the shared `do_DataAbort` handoff. Integration-wise it is the early-abort backend selected by `CPU_ABRT_EV4T` in Kconfig and built via the Makefile. Risk/study note: correctness depends on the macro’s Thumb decode shortcut only recognizing the special load case it cares about.
