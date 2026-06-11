# Research: sources/bpf-next/arch/csky/include/asm/smp.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/smp.h`
Declares SMP bring-up/IPI interfaces and exposes `raw_smp_processor_id()` through `thread_info->cpu`. Functions like `setup_smp`, `setup_smp_ipi`, `arch_send_call_function_*`, and `set_send_ipi` are implemented in `kernel/smp.c`. This header is the arch SMP contract; correctness depends on `thread_info->cpu` being maintained accurately.
