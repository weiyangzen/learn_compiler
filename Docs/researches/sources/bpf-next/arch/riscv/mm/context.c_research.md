# Research: sources/bpf-next/arch/riscv/mm/context.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/mm/context.c`
- Purpose and integration: MMU context switching and ASID allocation for process address spaces, plus deferred icache-flush handling during `switch_mm`.
- Key symbols/config/deps/risks: `use_asid_allocator` gates the advanced path; `current_version`, `context_asid_map`, per-CPU `active_context/reserved_context`, and rollover flushing implement generational ASIDs. Study the race-handling comments in `set_mm_asid()` and the fact that no-ASID mode relies on full local TLB flushes.
