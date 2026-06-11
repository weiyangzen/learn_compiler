# Research: sources/bpf-next/arch/mips/include/asm/cop2.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/cop2.h`
Purpose: COP2 presence/save/restore abstraction plus notifier registration for CU2 exceptions/ops. Key symbols: `cop2_present`, `cop2_lazy_restore`, `cop2_save/restore`, `enum cu2_ops`, `register_cu2_notifier()`, `cu2_notifier()`. Dependencies/integration: behavior changes sharply for Octeon and Loongson64, and otherwise compiles to no-ops. Risks/study: callers must respect that COP2 management is platform/CPU-specific and may be lazy-restored or absent entirely.
