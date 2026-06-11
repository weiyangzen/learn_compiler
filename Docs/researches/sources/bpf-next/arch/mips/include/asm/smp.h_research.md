# Research: sources/bpf-next/arch/mips/include/asm/smp.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/smp.h`
- Purpose: core MIPS SMP interface for CPU mapping, IPI action codes, sibling/core masks, and helpers for reschedule/call-function IPIs and hotplug.
- Important symbols: `raw_smp_processor_id()`, `__cpu_number_map`, `__cpu_logical_map`, `SMP_RESCHEDULE_YOURSELF`, `SMP_CALL_FUNCTION`, `SMP_ICACHE_FLUSH`, `cpu_coherent_mask`.
- Integration: this is the main arch-facing SMP header included broadly across the MIPS kernel.
- Risks/study notes: `raw_smp_processor_id()` explicitly blocks VDSO use via a compile-time error helper. Most helpers dereference `mp_ops` directly, so early boot ordering remains important.
