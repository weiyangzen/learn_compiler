# Research: sources/bpf-next/kernel/debug/kdb/kdb_io.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/debug/kdb/kdb_io.c`
- Purpose: architecture-independent KDB console input/output, including line editing, pager behavior, grep-style filtering, and the transition from KDB text mode into KGDB remote protocol mode.
- Important symbols: `kdb_getchar()` polls `kdb_poll_funcs[]` and decodes VT100 escape sequences; `kdb_read()` implements the command-line editor plus kallsyms tab completion; `vkdb_printf()` serializes output via `kdb_printf_cpu`, writes to debugger I/O plus registered consoles, handles pager prompts, and emulates `| grep`.
- Dependencies/integration: uses `dbg_io_ops`, `kdb_gdb_state_pass()`, `kallsyms_symbol_complete()`/`kallsyms_symbol_next()`, console SRCU iteration, nbcon atomic writes, and many KDB globals such as `kdb_prompt_str`, `kdb_nextline`, `kdb_grepping_flag`, and `KDB_STATE(KGDB_TRANS)`.
- Risks/study notes: static shared buffers (`kdb_buffer`, `tmpbuffer`) and global grep/pager state make this non-reentrant by design; output assumes other CPUs are stopped and console drivers tolerate reentrancy under `oops_in_progress`; input is polling/busy-wait based because interrupts/timers may be unavailable.
