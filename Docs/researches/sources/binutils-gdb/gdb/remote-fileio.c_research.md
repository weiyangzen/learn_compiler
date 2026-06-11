# Research: sources/binutils-gdb/gdb/remote-fileio.c

Source group: `group-000347-4819a69ef564`
Grouped report: `Docs/researches/groups/group-000347-4819a69ef564_research.md`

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
