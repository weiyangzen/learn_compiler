# Research: sources/bpf-next/arch/s390/include/asm/abs_lowcore.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/abs_lowcore.h`
Purpose/role: declares the absolute-lowcore mapping API and helpers to access per-CPU `struct lowcore` through a global virtual mapping. `ABS_LOWCORE_MAP_SIZE`, `abs_lowcore_map()`, `abs_lowcore_unmap()`, `get_abs_lowcore()`, and `put_abs_lowcore()` are the important symbols.

Dependencies/integration: depends on `NR_CPUS`, `struct lowcore`, and CPU pinning via `get_cpu()/put_cpu()`. Risk/study note: `get_abs_lowcore()` implicitly disables preemption until `put_abs_lowcore()` is called, so misuse creates subtle CPU-pinning bugs.
