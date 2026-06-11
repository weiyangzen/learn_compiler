# Research: sources/bpf-next/tools/testing/shared/linux/kernel.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/linux/kernel.h`
Purpose: foundational userspace replacement for key kernel macros/APIs. Important symbols/config: maps `printk/pr_*` to `printf`, stubs `schedule()`, defines `PAGE_SHIFT 12`, includes local and kernel headers, and suppresses `EXPORT_PER_CPU_SYMBOL_GPL`. Dependencies/integration: widely included by imported kernel code and other shared shims. Risks/study notes: semantics are intentionally weak; logging/scheduling/export behavior is not kernel-like, only sufficient for data-structure tests.
