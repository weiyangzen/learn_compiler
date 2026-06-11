# Research: sources/bpf-next/fs/dlm/user.h

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/user.h`
- Purpose: user-interface declarations for AST injection, device lifecycle, and daemon availability checks.
- Important symbols: `dlm_user_add_ast()`, `dlm_user_init/exit()`, `dlm_device_deregister()`, `dlm_user_daemon_available()`.
- Dependencies: opaque DLM lock/lockspace structs.
- Integration role: imported by lock/core code and module init/exit paths.
- Risks: none in-file.
- Study notes: exposed API is small because most ABI logic is internal to `user.c`.
