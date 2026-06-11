# Research: sources/bpf-next/tools/testing/shared/linux/percpu.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/linux/percpu.h`
Purpose: userspace per-CPU macro emulation. Important symbols: `DECLARE_PER_CPU`, `DEFINE_PER_CPU`, `this_cpu_*`, `per_cpu_ptr`, `per_cpu`. Dependencies/integration: used by imported kernel code that expects per-CPU APIs but can tolerate single-instance behavior. Risks/study notes: this is effectively global-state emulation, not per-CPU isolation.
