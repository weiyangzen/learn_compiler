# Research: sources/binutils-gdb/gdbsupport/agent.cc

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/agent.cc`
- Purpose: shared support for interacting with the in-process agent/helper thread from GDB or gdbserver.
- Important symbols: global flags `debug_agent`, `use_agent`; symbol cache `ipa_sym_addrs`; `agent_look_up_symbols`, `agent_run_command`, `agent_capability_check`, `agent_capability_invalidate`; helper thread ID cache.
- Dependencies: target APIs (`target_read/write_memory`, `target_continue_no_signal`, `target_stop_and_wait`), symbol lookup (`find_minimal_symbol_address`), UNIX-domain sockets when available, and exported symbol naming conventions from `agent.h`.
- Integration role: discovers agent-resident shared symbols, writes commands into the inferior, wakes the helper thread, synchronizes via a socket, and reads back results.
- Risks/study notes: caches are global rather than per-process (`helper_thread_id`, `agent_capability`, `all_agent_symbols_looked_up`); socket path length and writable tempdir are operational constraints; feature set is capability-bit driven.
