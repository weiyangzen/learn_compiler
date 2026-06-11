# Research: sources/bpf-next/arch/riscv/include/asm/perf_event.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/perf_event.h`
Adds perf/BPF register view and a helper macro to populate caller regs from current execution context. Integration is perf event sampling and BPF stack/introspection; the notable detail is that it sets `status = SR_PP` in synthesized caller regs.
