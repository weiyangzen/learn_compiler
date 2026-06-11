# Research: sources/binutils-gdb/gdbserver/target.h

Source group: `group-000410-d2d6f4351385`
Grouped report: `Docs/researches/groups/group-000410-d2d6f4351385_research.md`

## `sources/binutils-gdb/gdbserver/target.h`
Purpose: defines the abstract target backend interface and related helper macros/types used by gdbserver core.

Important symbols/configuration:
- `thread_resume`: per-thread resume action descriptor with `thread`, `kind`, `sig`, and optional step range.
- `process_stratum_target`: large virtual interface covering process control, wait/resume, registers, memory, breakpoints/watchpoints, tracepoints, qXfer features, non-stop, multi-process, memory tagging, branch tracing, thread metadata, filesystem view, and more.
- Macro wrappers like `target_create_inferior`, `myattach`, `target_supports_*`, `target_pause_all`, `target_install_fast_tracepoint_jump_pad` provide a C-style façade over `the_target`.
- Shared helper declarations: `read_inferior_memory`, `set_desired_thread`, `set_desired_process`, `mywait`, `target_pid_to_str`.

Dependencies/integration:
- Included by most gdbserver core files; this is the main backend contract surface.
- Couples to many other subsystems: breakpoint manager, tracepoints, regcache, waitstatus/resume enums, byte vectors, filesystem/stat.

Risks/study notes:
- The interface is broad; backend implementations must be careful to advertise `supports_*` consistently with implemented methods.
- Macro wrappers obscure call sites slightly; debugging often requires mapping macro to virtual method.
