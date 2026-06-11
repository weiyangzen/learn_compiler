# Research: sources/bpf-next/arch/arm64/kernel/sdei.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/sdei.c`
Purpose: arm64 SDEI event support, including per-CPU stacks/SCS stacks and event-return routing. Key symbols: per-CPU normal/critical stacks and shadow call stacks, `sdei_arch_get_entry_point()`, stack/SCS alloc/free helpers, `sdei_exit_mode`, and `do_sdei_event()`. Dependencies: SMCCC conduit choice, VMAP stacks, SCS allocator, exception/sysreg state, and firmware SDEI context APIs. Integration: prepares the dedicated execution environment required for firmware-delivered events and decides whether post-handler return should resume interrupted state or vector through IRQ-like paths. Risks/study notes: nested critical-over-normal handling motivates separate stacks; synchronous exceptions inside handlers are flagged unsafe because they can deadlock or break KVM assumptions.
