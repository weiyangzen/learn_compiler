# Research: sources/bpf-next/arch/hexagon/include/asm/smp.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/smp.h`
Purpose: SMP interface and IPI definitions. Key items: `raw_smp_processor_id()` reads `current_thread_info()->cpu`; `enum ipi_message_type` defines reschedule/call-function/stop/timer messages; externs declare send/start/unmask helpers. Dependencies/integration: paired with `kernel/smp.c` and timer code. Risks/study: message numbering is ABI-like between callers and `__handle_ipi()`.
