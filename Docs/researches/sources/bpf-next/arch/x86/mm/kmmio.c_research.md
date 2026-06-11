# Research: sources/bpf-next/arch/x86/mm/kmmio.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/kmmio.c`
- Purpose: low-level MMIO probing engine that traps accesses by clearing present bits on mapped MMIO pages and single-stepping faulting instructions.
- Important symbols/config: `struct kmmio_fault_page`, per-CPU `kmmio_context`, `arm_kmmio_fault_page()/disarm_kmmio_fault_page()`, `kmmio_handler()` on page fault, `post_kmmio_handler()` on debug trap, and RCU-based delayed teardown in `unregister_kmmio_probe()`.
- Dependencies/integration/risks/study notes: depends on `lookup_address()` page-table introspection, per-CPU state, die notifier registration, and consumers such as `mmiotrace`. Risks are inherent race windows while a page is temporarily re-armed/disarmed, recursive hits on the same CPU, and mixed 2M/4K handling only for levels explicitly supported.
