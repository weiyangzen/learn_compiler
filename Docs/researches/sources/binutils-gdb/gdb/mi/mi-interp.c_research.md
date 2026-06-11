# Research: sources/binutils-gdb/gdb/mi/mi-interp.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-interp.c`
- Purpose: implements the MI interpreter, its output channels, command execution wrapper, prompt behavior, and a large set of observer callbacks that emit MI async notifications.
- Important symbols/config: `mi_interp::do_init/resume/suspend/exec/pre_command_loop`; `mi_execute_command_wrapper`; notification suppression struct `mi_suppress_notification`; event emitters for threads, inferiors, stop reasons, running state, breakpoints, solibs, memory changes, parameters, traceframes, TSVs, and selected-context changes.
- Dependencies: interpreter framework, UI/output system, observer hooks, run control, inferior/thread/solib/tracepoint subsystems, MI command dispatcher, `mi_console_file`, `mi-common`.
- Integration role: this is the runtime MI frontend implementation. It bridges core GDB events/state transitions to protocol-compliant MI records on stdout/event channels.
- Risks: observer-driven output is highly stateful; correct suppression via `mi_suppress_notification` is critical to avoid duplicate/spurious frontend events; some backward-compatibility behavior is explicitly preserved (`^running`, prompt timing, “all” thread-id behavior), making the logic more complex.
- Study notes: if studying MI end-to-end, pair this file with `mi-cmds.c`: commands enter through the registry, and asynchronous state changes exit through these interpreter hooks.
