# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/trace.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/trace.c`
- Purpose: nVHE tracing backend built around a per-CPU simple ring buffer, with load/unload and reader control exposed via host hypercalls.
- Important symbols/config: per-CPU `__simple_rbs`; global `trace_buffer` tracks backing pages and lock; public hooks include `tracing_reserve_entry()`, `tracing_commit_entry()`, `__tracing_load()`, `__tracing_unload()`, `__tracing_enable()`, `__tracing_swap_reader()`, `__tracing_update_clock()`, `__tracing_reset()`.
- Dependencies/integration: includes `simple_ring_buffer.c` directly, uses hyp clock support, and admits/releases host memory through pKVM donation or pinning helpers depending on mode. Wired into host HVC handling in `hyp-main.c`.
- Risks/study notes: descriptor validation treats host input as untrusted and checks structure bounds, CPU numbering, and backing-page counts; protected mode switches between full donation for backing pages and per-page pinning for reader/writer mappings; clock updates spin until no CPU is mid-write.
