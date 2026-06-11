# Research: sources/bpf-next/include/linux/mmu_context.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmu_context.h`
- Purpose: generic wrapper/defaults for architecture MMU-context switching helpers.
- Important symbols/config:
  - Includes arch-provided `asm/mmu_context.h` and `asm/mmu.h`.
  - Defines fallback aliases/stubs: `switch_mm_irqs_off`, `leave_mm()`.
  - CPU-eligibility helpers/macros: `task_cpu_possible_mask`, `task_cpu_possible`, `task_cpu_fallback_mask`, with arch override support.
  - Default helpers: `mm_untag_mask()` returns all bits valid; `arch_pgtable_dma_compat()` returns true.
- Dependencies/integration:
  - Used by scheduler/context-switching and architecture-independent MM code that needs arch hooks.
- Risks:
  - Semantics are mostly arch-defined; generic defaults are intentionally minimal and may hide important arch-specific behavior when reading only this file.
- Study notes:
  - Think of this as the portability seam between generic MM/scheduler code and architecture MMU implementations.
