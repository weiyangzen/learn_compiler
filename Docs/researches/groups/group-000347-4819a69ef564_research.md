## `sources/binutils-gdb/gdb/remote-fileio.c`

Purpose: implements GDB’s host-side handler for Remote Serial Protocol file-I/O requests (`F...` packets). It parses syscall-like requests from a remote target, performs corresponding host operations, translates results/errors to the fileio ABI, and replies back over the remote transport.

Important symbols/configuration:
- `remote_fio_data`: global fd translation table from target-visible fds to host fds.
- Sentinel fds: `FIO_FD_INVALID`, `FIO_FD_CONSOLE_IN`, `FIO_FD_CONSOLE_OUT`.
- `remote_fio_system_call_allowed`: gates `system(3)` execution; controlled by CLI commands added in `initialize_remote_fileio`.
- Parsing helpers: `remote_fileio_extract_long`, `remote_fileio_extract_int`, `remote_fileio_extract_ptr_w_len`.
- Reply helpers: `remote_fileio_reply`, `remote_fileio_return_errno`, `remote_fileio_return_success`.
- Dispatch table `remote_fio_func_map[]` maps protocol operation names to handlers.

Dependencies and ABI details:
- Uses `target_read_memory`/`target_write_memory` to move pathname/buffer/stat payloads between GDB and inferior memory.
- Uses `gdbsupport/fileio.h` conversion helpers (`fileio_to_host_openflags`, `host_to_fileio_stat`, `host_to_fileio_error`, etc.) to preserve protocol ABI and endian/layout expectations.
- Emits replies with `putpkt`, so this is tightly coupled to remote protocol packet flow and quit handling.
- `remote_fileio_to_host_stat` performs the reverse conversion for incoming `fio_stat`.

Integration role:
- `remote_fileio_request` is the unified entry point used by remote wait paths; it installs a temporary quit handler, handles pending Ctrl-C, dispatches the request, and converts GDB exceptions into protocol-level `EINTR`/`EIO`.
- `remote_fileio_reset` closes mapped host fds and clears per-session state when the remote connection/inferior is reset.
- CLI integration exposes `set/show remote system-call-allowed`.

Risks / edge cases:
- Global mutable state (`remote_fio_data`, static console read leftovers, quit handler swap) is not reentrant and assumes single active handling context.
- `remote_fileio_extract_long` mutates the input buffer in place by inserting NUL terminators; callers must own writable packet storage.
- `remote_fileio_func_read` uses static `remaining_buf`/`remaining_length` for console input, which persists across requests and may couple unrelated inferiors/sessions if reset paths miss it.
- `system(3)` is intentionally dangerous and only blocked by a runtime boolean; this is a security-sensitive escape hatch.
- Several handlers only support regular files/directories and normalize host-specific errno behavior, especially on Cygwin.

Study notes:
- The most important logic is the ABI translation layer: packet text -> host syscall arguments -> host syscall -> fileio error/stat encoding.
- `remote_fileio_reply` also appends `,C` when Ctrl-C is pending, so signal semantics are partly encoded in replies, not only exceptions.
- Console fds are virtualized as target fds `0/1/2`, never real host descriptors.

## `sources/binutils-gdb/gdb/remote-fileio.h`

Purpose: public interface for the remote file-I/O subsystem.

Important symbols/configuration:
- Declares `remote_fileio_request`, `remote_fileio_reset`, `initialize_remote_fileio`.
- Declares `remote_fileio_to_host_stat` for decoding protocol `fio_stat` structures into host `struct stat`.

Dependencies and integration:
- Includes `gdbsupport/fileio.h`, which defines the wire-format types like `fio_stat`.
- Forward-declares `remote_target` and `cmd_list_element`, keeping consumers decoupled from implementation details.

Risks / study notes:
- The header is intentionally narrow: most protocol parsing/dispatch/state is private to the `.c` file.
- `remote_fileio_to_host_stat` is the only visible decoding helper, suggesting the primary external need is consuming remote `stat` results elsewhere in GDB.

## `sources/binutils-gdb/gdb/remote-notif.c`

Purpose: implements async remote notification handling for the GDB remote protocol. It parses notification packets, tracks unacknowledged events, queues them, and schedules safe follow-up processing.

Important symbols/configuration:
- `notif_debug`: runtime debug flag exposed through `set/show debug notification`.
- `notifs[]`: static registry of supported notification clients; currently only `notif_client_stop`.
- `remote_notif_ack` and `remote_notif_parse`: shared helpers around client-specific parse/ack callbacks.
- `handle_notification`: main packet classifier and queueing logic.
- `remote_notif_process`: drains queued notification types and asks each client to fetch pending events if allowed.
- `remote_async_get_pending_events_handler`: event-loop callback used in non-stop mode.

Dependencies and integration role:
- Depends on `notif_client` implementations defined elsewhere, especially `notif_client_stop`.
- Uses async event loop primitives (`create_async_event_handler`, `mark_async_event_handler`, `clear_async_event_handler`).
- Integrates with target execution mode: non-stop mode defers notification processing via async token; all-stop mode intentionally postpones processing until protocol sequencing is safe.
- `remote_notif_state_allocate` creates per-remote notification state and registers the event source.

Risks / edge cases:
- Correctness depends on strict sequencing with the stub: only one unacknowledged event per notification type is tracked in `pending_event[]`.
- Unknown notifications are ignored for forward compatibility; this prevents breakage but may hide unsupported new features.
- The comment around all-stop vs non-stop is critical: sending `vNotif` at the wrong time can violate the expected stop-reply sequence.

Study notes:
- This file is mostly orchestration, not payload semantics. The interesting abstraction is `notif_client`: parse, ack, pending-event eligibility, and event allocation are all delegated.
- `handle_notification` stores parsed events only after successful parse, avoiding partial pending state on exceptions.

## `sources/binutils-gdb/gdb/remote-notif.h`

Purpose: defines the type system and state container for async remote notifications.

Important symbols/configuration:
- `struct notif_event`: polymorphic base type for notification payloads.
- `notif_event_up`: `std::unique_ptr<notif_event>`.
- `enum REMOTE_NOTIF_ID`: stable indexes for notification client slots; currently `REMOTE_NOTIF_STOP` and `REMOTE_NOTIF_LAST`.
- `struct notif_client`: callback vtable describing one notification type:
  - `name`
  - `ack_command`
  - `parse`
  - `ack`
  - `can_get_pending_events`
  - `alloc_event`
  - `id`
- `struct remote_notif_state`: per-remote mutable state with `notif_queue`, async token, and `pending_event[]`.

Dependencies and integration:
- Uses `<list>` and `<memory>`.
- Relies on `DISABLE_COPY_AND_ASSIGN`, async event handler type, and `remote_target` definitions from broader GDB headers.
- Exposes `notif_client_stop` and `notif_debug` for cross-module use.

Risks / study notes:
- `pending_event` is indexed by `REMOTE_NOTIF_ID`, so enum order and `notifs[]` order must stay aligned; `remote-notif.c` enforces this with a `static_assert`.
- This interface assumes at most one pending event per client type, matching the stub-side acknowledgment contract.

## `sources/binutils-gdb/gdb/remote-sim.c`

Purpose: implements GDB’s built-in simulator target (`target sim`). It bridges GDB’s target interface to the simulator API (`sim_open`, `sim_resume`, `sim_read`, register access, memory map, command passthrough).

Important symbols/configuration:
- `sim_inferior_data`: per-inferior state containing simulator descriptor, synthetic `ptid`, loaded-program flag, pending resume signal/step mode.
- `next_pid` / `INITIAL_PID`: synthetic PID allocation for simulator inferiors.
- `gdbsim_target`: concrete target class deriving from `memory_breakpoint_target<process_stratum_target>`.
- `gdbsim_is_open`, `sim_argv`: module-global lifecycle state for simulator connection and persistent open arguments.
- `gdb_callback`: host callback table passed into simulator instances; initialized by `init_callbacks`.

Dependencies and integration role:
- Heavy integration with GDB target/inferior/thread infrastructure (`inferior`, `ptid_t`, `regcache`, `target_waitstatus`, breakpoint insertion, `inferior_appeared`, `generic_mourn_inferior`).
- Heavy integration with simulator API (`sim_open/close/load/create_inferior/resume/stop_reason/read/write/fetch_register/store_register/info/memory_map/do_command/complete_command`).
- `gdbsim_target_open` registers the target session, synthesizes simulator argv from GDB state (`--sysroot`, selected endianness, selected architecture), opens the first simulator instance, and pushes the target.
- `INIT_GDB_FILE (remote_sim)` registers the target and `sim` command.

Behavioral highlights:
- Multiple inferiors are supported only if the underlying simulator returns distinct `SIM_DESC`s; otherwise the code errors out to prevent shared-state aliasing.
- Register access uses `gdbarch_register_sim_regno` translation and supports “ignore” / “does not exist” cases.
- Memory transfers go through `sim_read`/`sim_write`, but only after a program is loaded.
- `wait` installs a temporary SIGINT handler that calls `interrupt()`, then resumes the sim and converts simulator stop reasons into GDB wait statuses.

Risks / edge cases:
- Global `sim_argv` and `gdbsim_is_open` mean target open/close behavior is centralized and stateful.
- `wait` comments admit lack of multi-inferior concurrent execution support; `minus_one_ptid` collapses to current inferior.
- `interrupt()` iterates `all_inferiors()` rather than `all_inferiors(this)`, which is broader than some other methods and worth checking in context.
- Simulator command passthrough invalidates registers conservatively with `registers_changed()`, implying commands may arbitrarily mutate target state.
- Signal handling in `wait` mixes `sigaction` and fallback `signal`; portability behavior matters here.

Study notes:
- The file is best read as three layers:
  1. Per-inferior simulator lifecycle (`sim_inferior_data`, `get_sim_inferior_data`).
  2. `target_ops` overrides in `gdbsim_target`.
  3. Host callback glue and CLI plumbing.
- The key architectural tension is that GDB supports multiple inferiors/threads, while many simulators are single-instance/single-thread abstractions; much of the code exists to bridge that mismatch safely.
