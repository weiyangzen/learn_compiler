# Research: sources/bpf-next/kernel/debug/kdb/kdb_private.h

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/debug/kdb/kdb_private.h`
- Purpose: private KDB interface shared by the implementation files. It defines command return codes, debug flags, platform formatting macros, symbol-table structs, state bits, breakpoint structs, and key helper prototypes.
- Important symbols/configuration: `KDB_CMD_*` return values, `KDB_STATE_*` bitmask/macros, `kdb_symtab_t`, `kdb_bp_t`, `KDB_SP_*` printing flags, `KDB_WORD_SIZE`, and config-gated declarations under `CONFIG_KGDB_KDB` / `CONFIG_KDB_KEYBOARD`.
- Dependencies/integration: includes `linux/kgdb.h` and `../debug_core.h`; centralizes access to `kgdb_info` through `KDB_TSK()`/`KDB_TSKREGS()` and to debugger global state through `KDB_STATE_SET/CLEAR`.
- Risks/study notes: this header is effectively the internal ABI of KDB; understanding its flag layout is necessary before reading control flow in `kdb_debugger.c`, `kdb_io.c`, and `kdb_main.c`.
