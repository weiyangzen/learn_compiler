# Research: sources/bpf-next/arch/x86/include/asm/trace/irq_vectors.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/trace/irq_vectors.h`
Purpose: tracepoints for x86 local APIC interrupt-vector entry/exit and vector management lifecycle. It covers runtime interrupt handlers and vector allocation/configuration bookkeeping.

Important symbols/configuration: `CONFIG_X86_LOCAL_APIC` gates the entire body; `DEFINE_IRQ_VECTOR_EVENT(name)` generates paired `name_entry`/`name_exit` events from event class `x86_irq_vector`. Additional config gates cover `CONFIG_IRQ_WORK`, `CONFIG_SMP`, `CONFIG_X86_MCE_THRESHOLD`, `CONFIG_X86_MCE_AMD`, and `CONFIG_X86_THERMAL_VECTOR`. There are also management events such as `vector_config`, `vector_update`, `vector_clear`, `vector_alloc`, `vector_activate`, `vector_deactivate`, `vector_teardown`, and `vector_free_moved`.

Dependencies/integration: depends on tracepoint infrastructure plus APIC/IRQ vector allocator call sites. `TRACE_EVENT_PERF_PERM(irq_work_exit, ...)` explicitly blocks perf sampling of `irq_work_exit` to avoid recursive irq-work/perf loops.

Risks/study notes: this is heavily macro-generated, so symbol expansion order matters. Several allocation events normalize return values (`ret < 0` zeroes vector, `ret > 0` coerces ret to 0), which is easy to miss when interpreting traces. `TRACE_INCLUDE_PATH` is `.` here, unlike the trace subdirectory headers above.
