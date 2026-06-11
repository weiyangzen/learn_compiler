# Research: sources/bpf-next/arch/mips/kernel/perf_event.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/perf_event.c`
Purpose: kernel-side perf callchain collection for MIPS.

Key symbols/configuration: `perf_callchain_kernel()` and helper `save_raw_perf_callchain()`. Userspace callchains are intentionally left empty in this file.

Dependencies/integration: uses `struct perf_callchain_entry_ctx`, task stack helpers, `__kernel_text_address()`, and `unwind_stack()` when `CONFIG_KALLSYMS` is available; otherwise falls back to raw stack scanning.

Risks/study notes: raw stack scanning is heuristic and may collect false positives, while unwinding depends on valid kernel stack/return address state. The `raw_show_trace` fallback shows perf reuses trace/debug preferences for callchain strategy.
