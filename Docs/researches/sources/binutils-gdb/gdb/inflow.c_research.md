# Research: sources/binutils-gdb/gdb/inflow.c

Source group: `group-000321-3ad6c18155d8`
Grouped report: `Docs/researches/groups/group-000321-3ad6c18155d8_research.md`

## `sources/binutils-gdb/gdb/inflow.c`
Purpose: Unix/native terminal and signal handoff layer for inferiors. It preserves/restores TTY state across inferior stop/resume, handles controlling-terminal changes for spawned inferiors, and routes Ctrl-C/job-control correctly.

Important symbols/configuration:
- Per-inferior terminal cache: `terminal_info` with `run_terminal`, `ttystate`, `process_group`, `tflags`.
- Global terminal snapshots:
  - `our_terminal_info`
  - `initial_gdb_ttystate`
  - `gdb_tty_state`
  - transient `inferior_thisrun_terminal`
- Public hooks used via target terminal API:
  - `child_terminal_init`
  - `child_terminal_inferior`
  - `child_terminal_ours`
  - `child_terminal_ours_for_output`
  - `child_terminal_save_inferior`
  - `child_terminal_info`
  - `child_interrupt`
  - `child_pass_ctrlc`
- Spawn/TTY setup path:
  - `new_tty_prefork`
  - `create_tty_session`
  - `new_tty`
  - `new_tty_postfork`
- SIGINT trap helpers for attached/rerouted inferiors: `set_sigint_trap`, `clear_sigint_trap`.

Dependencies/integration:
- Uses serial/TTY abstraction (`serial_*`), job control detection, inferior registry storage, target terminal state enums, observer cleanup (`inferior_exit` observer), and host syscalls (`fcntl`, `tcsetpgrp`, `setsid`, `ioctl`, `kill`).
- Stores its private per-inferior state via `registry<inferior>::key<terminal_info>`.

Risks:
- Behavior depends heavily on host features/macros (`HAVE_TERMIOS_H`, `HAVE_SETSID`, `TIOCSCTTY`, `__CYGWIN__`, `_WIN32`).
- Terminal-sharing detection is heuristic when direct inspection fails; fallback may wrongly assume shared input terminal.
- Foreground process-group handling is subtle in multi-inferior scenarios; comments explicitly note that the first resumed inferior’s settings can “win”.
- Signal forwarding differs between job-control and non-job-control environments; mistakes here can send SIGINT to GDB or the wrong process group.

Study notes:
- `sharing_input_terminal(inferior *)` is the key policy function for when GDB saves/restores terminal state.
- `child_terminal_inferior` vs `child_terminal_ours_1` defines the core state machine for terminal ownership.
- `copy_terminal_info`/`swap_terminal_info` matter for inferior cloning/switching flows even though they are small helpers.
