# Research: sources/bpf-next/include/linux/mmdebug.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmdebug.h`
- Purpose: MM-specific debug/assertion wrapper layer that enriches failures with page/VMA/MM dumps and compiles out under non-debug configs.
- Important symbols/config:
  - Dump hooks: `dump_page`, `dump_vma`, `dump_mm`, `dump_vmg`, `vma_iter_dump_tree`.
  - Under `CONFIG_DEBUG_VM`, macros such as `VM_BUG_ON_*`, `VM_WARN_ON_*`, `VM_WARN_ONCE`, `VM_WARN` emit diagnostics plus state dumps.
  - Additional config-gated helpers: `VM_WARN_ON_IRQS_ENABLED()`, `VIRTUAL_BUG_ON()`, `VM_BUG_ON_PGFLAGS()`.
- Dependencies/integration:
  - Used pervasively across MM code to assert invariants with subsystem-specific context.
- Risks:
  - In debug builds these are real BUG/WARN sites; conditions must remain side-effect free.
  - In non-debug builds many macros collapse to `BUILD_BUG_ON_INVALID`, so they are compile-time type checking only.
- Study notes:
  - Helpful for reverse-mapping failure sites in MM code; the macro flavor usually indicates the object expected to be dumped.
