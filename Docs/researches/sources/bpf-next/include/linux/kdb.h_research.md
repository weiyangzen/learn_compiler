# Research: sources/bpf-next/include/linux/kdb.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kdb.h`
- Purpose: architecture-independent KDB interface: command registration, permissions, entry reasons, global flags, and optional KGDB/KDB runtime APIs.
- Important symbols/config:
  - command model: `kdb_cmdflags_t`, `kdb_func_t`, `kdbtab_t`, enable-bit masks and repeat flags.
  - runtime state: `kdb_flags`, `KDB_FLAG_*`, `kdb_reason_t`, error codes like `KDB_BADADDR`, `KDB_NOPERM`.
  - APIs: `kdb_printf()`, `kdb_register()`, `kdb_unregister()`, `kdb_send_sig()`, `kdb_walk_kallsyms()`.
- Dependencies: lists, SMP, scheduling, atomics, optional `CONFIG_KGDB_KDB` and `CONFIG_KALLSYMS`.
- Integration role: provides the debugger shell’s extensibility and its bridge to printk, CPUs, tasks, and symbol walking.
- Risks:
  - a large amount of functionality compiles away to inert stubs when `CONFIG_KGDB_KDB` is off;
  - command flags mix user permissions and internal behavior bits, so incorrect flag composition can expose unsafe commands.
- Study notes: the “no args shift” mechanism lets the same command have stricter permissions when invoked with arguments.
