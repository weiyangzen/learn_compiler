# Research: sources/bpf-next/fs/binfmt_script.c

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/binfmt_script.c`
- Purpose: minimal `#!` script loader that converts a script exec into an interpreter exec.
- Key flow: `load_script()` verifies `#!`, carefully parses only the first buffered line without assuming full NUL termination, rejects truncated interpreter paths, optionally extracts one interpreter argument, removes old `argv[0]`, pushes script path/interpreter arg/interpreter name into the new argv, updates `bprm->interp`, and opens the interpreter with `open_exec()`.
- Integration/risk notes: depends on generic binfmt helpers (`remove_arg_zero`, `copy_string_kernel`, `bprm_change_interp`) and `BINPRM_FLAGS_PATH_INACCESSIBLE`. The interesting subtlety is the parser: interpreter path must be complete in `bprm->buf`, while interpreter arguments may be truncated because the interpreter can reread the script.
