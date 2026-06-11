# Research: sources/binutils-gdb/gdbserver/target.cc

Source group: `group-000410-d2d6f4351385`
Grouped report: `Docs/researches/groups/group-000410-d2d6f4351385_research.md`

## `sources/binutils-gdb/gdbserver/target.cc`
Purpose: target-layer glue and default `process_stratum_target` implementations. It binds the active target backend to gdbserver core and supplies shared wrappers for memory, wait, process/thread selection, terminal stubs, and default unsupported operations.

Important symbols/configuration:
- Global backend pointer: `process_stratum_target *the_target`; set by `set_target_ops`.
- Selection helpers: `set_desired_thread`, `set_desired_process` map `client_state.general_thread` to current thread/process.
- Memory wrappers: `read_inferior_memory`, `target_write_memory`, `target_read_memory`, `target_read_uint32`; they apply breakpoint-shadow logic via `check_mem_read`/`check_mem_write`.
- Wait/lifecycle wrappers: `mywait`, `target_wait`, `target_stop_and_wait`, `target_mourn_inferior`, `target_continue[_no_signal]`, `kill_inferior`.
- Formatting: `target_pid_to_str`.
- Default virtual methods on `process_stratum_target` mostly return `false`/`0`/unsupported or `gdb_assert_not_reached`.

Dependencies:
- Uses `server.h` session state, tracepoint/hostio hooks, `gdb_agent_about_to_close`, break-memory helpers, current process/thread globals.
- Serves as common code for platform-specific target subclasses defined elsewhere.

Integration role:
- Defines the contract that `server.cc` and `remote-utils.cc` depend on when querying capabilities or performing process/register/memory actions.
- `mywait` additionally normalizes `TARGET_WAITKIND_LOADED` into a stopped event and emits user-facing exit diagnostics unless transport is stdio.

Risks:
- Behavior depends on `client_state.general_thread`; stale thread selection can degrade many commands.
- Default methods often assert instead of failing gracefully if callers skip capability checks.
- `target_write_memory` special-cases zero-length writes because GDB probes `X` packet support that way; this is protocol-sensitive glue.

Study notes:
- Treat `process_stratum_target` as the backend ABI for gdbserver ports.
- Cross-check callers’ `supports_*` guards before invoking target methods that default to assertions.
