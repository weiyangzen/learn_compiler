# Research: sources/binutils-gdb/gdb/gnu-nat.h

Source group: `group-000312-b6eb4dd60fbd`
Grouped report: `Docs/researches/groups/group-000312-b6eb4dd60fbd_research.md`

## `sources/binutils-gdb/gdb/gnu-nat.h`
- Purpose: public/internal header for the GNU/Hurd native target, defining thread/task records and the `gnu_nat_target` target class.
- Important symbols/configuration: Mach `thread_info` name workaround; global `gnu_current_inf`; `struct proc` with ports, suspend counts, cached thread state, exception-port bookkeeping, and fetched-register tracking; helper APIs `inf_tid_to_thread`, `inf_threads`, `inf_update_procs`, `proc_string`; debug macros `proc_debug` and `debug`; `struct gnu_nat_target : public inf_child_target` with overridden target methods and Hurd-specific helpers.
- Dependencies: Mach headers, `inf-child.h`, GDB thread/target base types.
- Integration role: declares the concrete target interface consumed by the rest of GDB and separates reusable proc/thread declarations from the large implementation file.
- Risks: `struct proc` exposes mutable low-level state broadly; correctness depends on external code respecting suspend-count, exception-port, and cache invariants. The `find_memory_regions` declaration includes a `void *data` parameter while the implementation shown only takes `func`, which is worth checking against the actual base signature.
- Study notes: use this as the map for `gnu-nat.c`; `proc` fields (`sc`, `cur_sc`, `run_sc`, `pause_sc`, `resume_sc`, `detach_sc`) are the key to understanding scheduling behavior.
