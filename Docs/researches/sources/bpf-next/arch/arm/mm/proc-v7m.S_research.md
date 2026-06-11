# Research: sources/bpf-next/arch/arm/mm/proc-v7m.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/proc-v7m.S`
Purpose: ARMv7-M / Cortex-M processor backend for nommu systems, with minimal proc lifecycle hooks plus Cortex-M7 cache handling and setup. Important symbols: `cpu_v7m_*`, `cpu_cm7_*`, `__v7m_setup`, `__v7m_cm7_setup`, and `__v7m_proc` proc-info macro; M7-specific cache bits use `V7M_SCB_*` registers and `v7m_cache_fns`. Dependencies/integration: depends on `asm/v7m.h`, vector table symbol `vector_table`, thread stack symbols, and `define_processor_functions ... nommu=1`; proc-info entries map M55/M33/M7/M4/M3 IDs to setup functions. Risks/study notes: setup rewrites the SVC vector temporarily and switches privilege/stack context, so bring-up bugs here are hard to diagnose; non-M7 backends are mostly no-ops because there is no MMU.
