# Research: sources/bpf-next/arch/um/include/shared/kern_util.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/kern_util.h`
- Purpose: broad declaration hub for UML kernel/host utility functions.
- Important symbols: stack alloc/free, signal/trap handlers, `do_IRQ()`, `start_uml()`, `uml_cleanup()`, sleepability checks, signal helpers, `kasan_map_memory()`, and many core entrypoints.
- Dependencies/integration: included widely across UML kernel code.
- Risks/study notes: this is a high-fanout internal API surface; changing contracts here ripples across memory, trap, scheduling, and boot code.
