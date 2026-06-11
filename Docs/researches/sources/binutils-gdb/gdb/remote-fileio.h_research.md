# Research: sources/binutils-gdb/gdb/remote-fileio.h

Source group: `group-000347-4819a69ef564`
Grouped report: `Docs/researches/groups/group-000347-4819a69ef564_research.md`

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
