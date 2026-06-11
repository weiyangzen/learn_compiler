# Research: sources/bpf-next/include/linux/trace_recursion.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/trace_recursion.h`
- Purpose: recursion-detection helpers for tracing/ftrace paths, including context-sensitive bits for NMI/IRQ/softirq/normal execution.
- Important symbols/configuration: bit layout in `current->trace_recursion`, `trace_test_and_set_recursion()`, `trace_clear_recursion()`, and ftrace wrappers `ftrace_test_recursion_trylock()` / `_unlock()`. Optional features: `CONFIG_FTRACE_RECORD_RECURSION`, `CONFIG_FTRACE_VALIDATE_RCU_IS_WATCHING`.
- Dependencies: interrupt context helpers, scheduler `current`, preemption control.
- Integration role: protects tracing from self-recursion and tracks transition cases where interrupt context changes before `preempt_count` is updated.
- Risks: correctness depends on bit ordering and preemption assumptions; misuse outside promised contexts could leave bits set or preemption disabled; transition-bit logic intentionally allows a one-level escape hatch.
- Study notes: `TRACE_CONTEXT_BITS` and start offsets (`TRACE_FTRACE_START`, `TRACE_LIST_START`, `TRACE_EVENT_START`) explain the packed bit layout.
