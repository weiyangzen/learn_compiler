# Research: sources/binutils-gdb/sim/cris/sim-main.h

Source group: `group-000609-88c53c13d903`
Grouped report: `Docs/researches/groups/group-000609-88c53c13d903_research.md`

## `sources/binutils-gdb/sim/cris/sim-main.h`
Purpose: CRIS target-private simulator header. It defines the per-thread and per-CPU data structures that the rest of the CRIS simulator shares.

Important symbols/configuration: `struct cris_sim_mmapped_page` tracks simulator-managed mmap pages as a reverse-sorted linked list. `struct cris_thread_info` stores lightweight thread emulation state: simulated TIDs/PPIDs, signal masks/pending flags, saved CPU contexts, pipe wait markers, scheduling timestamps, and syscall suspension state. `struct cris_sim_cpu` wraps profiling fields, optional interrupt delivery hook, process memory limits (`endmem`, `endbrk`, `stack_low`), thread table, shared signal handlers, syscall bookkeeping, and CPU-model-specific `cpu_data` or placeholder storage. Macros like `CRIS_SIM_CPU`, `CPU_CRIS_MISC_PROFILE`, and `SIM_CORE_SIGNAL` are the main access points.

Dependencies: Includes CGEN/CRIS opcode and simulator headers plus `cris-sim.h`; the `cpu_data` layout depends on which `WANT_CPU_CRISV*` define is active at compile time.

Integration role: This header is the contract between `sim-if.c`, `traps.c`, and CPU-model-specific semantic code. `sim_open` allocates `sizeof(struct cris_sim_cpu)` as extra CPU data, and syscall/signal code in `traps.c` mutates these fields directly.

Risks: Layout is compile-time shape-shifted by `WANT_CPU_*` defines, and comments explicitly warn about bugs if code assumes a stable size/layout beyond the common prefix. Signal/threading support is tightly packed into ad hoc fields rather than abstract APIs, so invariants are distributed across files.

Study notes: Read this before `traps.c`; almost every CRIS runtime behavior there hangs off `cris_sim_cpu` and `cris_thread_info`.
