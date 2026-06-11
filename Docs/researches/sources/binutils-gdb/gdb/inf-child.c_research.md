# Research: sources/binutils-gdb/gdb/inf-child.c

Source group: `group-000320-815799b3f400`
Grouped report: `Docs/researches/groups/group-000320-815799b3f400_research.md`

## `sources/binutils-gdb/gdb/inf-child.c`
- Purpose: base implementation for native child-process targets, providing default terminal control, file-I/O passthrough, attach/run capability flags, and target-stack lifecycle behavior.
- Important symbols/configuration: `inf_child_target_info`, `host_status_to_waitstatus`, `inf_child_explicitly_opened`, `inf_child_open_target`, and `inf_child_target::maybe_unpush_target`.
- Dependencies: relies on generic target/inferior/process-stratum machinery, host file APIs, agent support, and terminal helpers like `child_terminal_*`.
- Integration role: concrete native targets derive from `inf_child_target` and inherit common behavior while implementing architecture/OS-specific register and process control.
- A key policy detail is target lifetime: if the user explicitly does `target native`, the target stays pushed; otherwise it is auto-unpushed when the last inferior is gone.
- File-I/O methods (`fileio_open`, `pread/pwrite`, `lstat`, `unlink`, `readlink`) map GDB remote-style file operations onto host syscalls with target error-code translation.
- Risks/study notes: this class assumes host/native semantics and does little validation beyond syscall translation; lifecycle behavior around multi-inferior `follow_exec` and implicit/explicit target pushing is the main control-flow area to trace.
