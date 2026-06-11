# Research: sources/bpf-next/arch/arm/kernel/entry-armv.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/entry-armv.S`
Purpose: primary ARMv3+ exception, syscall, context-switch, vector-stub, and kuser-helper assembly for non-v7M CPUs. Important symbols/config: exception entry macros (`svc_entry`, `usr_entry`, `irq_handler`, abort helpers), handlers like `__irq_usr`, `__dabt_svc`, `__switch_to`, vector tables, `__kuser_*` helpers, and optional branch-history hardening paths. Dependencies/integration: deeply coupled to `entry-header.S`, `asm-offsets`, processor abort hooks, tracing, KASAN/VMAP stack, and syscall tables. Risks/study: this is one of the highest-risk files in the arch: register save layouts, CPSR/SPSR transitions, overflow handling, and user-helper restart fixups must all stay exact.
