# Research: sources/bpf-next/kernel/debug/kdb/kdb_support.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/debug/kdb/kdb_support.c`
- Purpose: shared support helpers for symbol lookup, address-safe memory access, physical memory reads, string duplication, symbol formatting, and task-state classification.
- Important symbols: `kdbgetsymval()` and `kdbnearsym()` wrap kallsyms; `kallsyms_symbol_complete()` / `kallsyms_symbol_next()` implement tab completion; `kdb_getarea_size()` / `kdb_putarea_size()` and `kdb_getword()` / `kdb_putword()` are the safe memory primitives; `kdb_task_state_char()` and `kdb_task_state()` drive `ps`/`bta` filtering.
- Dependencies/integration: relies on kallsyms walkers, `copy_from_kernel_nofault`, `copy_to_kernel_nofault`, `kmap_local_page`, and KDB suppression/state flags.
- Risks/study notes: `kdbnearsym()` and completion helpers use static name buffers, acceptable only because KDB assumes single-threaded debugger execution; bad-address reporting is intentionally suppressed after the first failure until a later successful access clears `SUPPRESS`.
