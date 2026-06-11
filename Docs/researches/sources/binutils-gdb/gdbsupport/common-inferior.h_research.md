# Research: sources/binutils-gdb/gdbsupport/common-inferior.h

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/common-inferior.h`
- Purpose: declarations for inferior-launch helpers and policy flags.
- Important symbols: `get_exec_wrapper`, `get_inferior_cwd`, `startup_with_shell`, and template declaration for `construct_inferior_arguments`.
- Dependencies: `array-view.h`.
- Integration role: exposes shared launch-time state and argument marshalling functionality.
- Risks/study notes: actual storage/definitions for `get_exec_wrapper` and `get_inferior_cwd` are external to this subset.
