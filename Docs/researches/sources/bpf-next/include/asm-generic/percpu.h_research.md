# Research: sources/bpf-next/include/asm-generic/percpu.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/percpu.h`
- Purpose: generic per-CPU address-space qualifiers, offset calculation, and fallback implementations of raw/this_cpu operations.
- Key symbols/config: `__percpu_qual`, `per_cpu_offset`, `my_cpu_offset`, `arch_raw_cpu_ptr`, many `raw_cpu_*` and `this_cpu_*` helpers including cmpxchg/try_cmpxchg; behavior differs with `CONFIG_SMP` and `CONFIG_DEBUG_PREEMPT`.
- Dependencies/integration: fundamental to all per-CPU storage access across the kernel.
- Risks/study notes: fallback ops often disable preemption or IRQs, so they are correct but not cheap; this file is central to concurrency semantics and codegen quality.
