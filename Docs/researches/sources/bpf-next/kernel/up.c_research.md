# Research: sources/bpf-next/kernel/up.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/up.c`
- Purpose: uniprocessor implementations of SMP-style helper APIs.
- Important symbols: `smp_call_function_single()`, `smp_call_function_single_async()`, `on_each_cpu_cond_mask()`, `smp_call_on_cpu()`.
- Dependencies/config: assumes only CPU 0 exists; uses local IRQ disable and optional `hypervisor_pin_vcpu()`.
- Integration role: provides API-compatible stubs so generic code can call SMP helpers even on UP kernels.
- Risks: callers passing nonzero CPU receive `-ENXIO`; semantics intentionally mimic SMP conditions by disabling preemption/IRQs where needed.
- Study notes: this file is mostly semantic compatibility glue.
