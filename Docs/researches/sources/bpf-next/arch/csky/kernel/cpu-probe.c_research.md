# Research: sources/bpf-next/arch/csky/kernel/cpu-probe.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/cpu-probe.c`
Implements `/proc/cpuinfo` seq operations for C-SKY, including per-CPU control-register dumps. It reads CPU/product IDs via `mfcr("cr13")`, emits cache/MMU feature registers, and uses `smp_call_function_single` to run on each CPU. Integration is informational only; risk is reliance on bootloader/debugger having initialized feature registers meaningfully.
