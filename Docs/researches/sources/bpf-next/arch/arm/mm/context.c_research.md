# Research: sources/bpf-next/arch/arm/mm/context.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/context.c`
Purpose: ASID/context-ID management for ARM MMU context switching, including generation rollover, per-CPU active/reserved ASID tracking, and TLB flush coordination. Important symbols/config: `asid_generation`, `asid_map`, per-CPU `active_asids`/`reserved_asids`, `check_and_switch_context()`, `new_context()`, `flush_context()`, optional `CONFIG_PID_IN_CONTEXTIDR` notifier, LPAE vs non-LPAE `cpu_set_reserved_ttbr0()`, and erratum helper under `CONFIG_ARM_ERRATA_798181`. Integration/risk/study notes: tightly coupled to `cpu_switch_mm`, TLB/cache maintenance, and `mm->context.id`; races around rollover and reserved ASID propagation are the main correctness hazard, and the comments about speculative walks explain why classic MMU needs temporary TTBR0 reservation.
