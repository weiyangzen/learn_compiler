# Research: sources/bpf-next/arch/arm/mm/abort-nommu.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/abort-nommu.S`
Provides `nommu_early_abort` for CPUs without MMU fault status registers, zeroing `r0/r1` in place of FAR/FSR and forwarding to `do_DataAbort`. It is selected by `CONFIG_CPU_ABRT_NOMMU` and used on `!CPU_CP15_MMU` paths. Integration role is to keep the generic abort pipeline uniform despite missing hardware diagnostics. Risk/study note: downstream handlers must interpret zero FAR/FSR as “unknown,” not a valid decoded fault.
