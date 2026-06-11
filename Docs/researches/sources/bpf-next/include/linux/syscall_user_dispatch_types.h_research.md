# Research: sources/bpf-next/include/linux/syscall_user_dispatch_types.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/syscall_user_dispatch_types.h`
- Purpose: type definition for per-task syscall user dispatch state.
- Important symbols/config: `struct syscall_user_dispatch` stores a user selector pointer, offset/length window, and `on_dispatch` state when `CONFIG_GENERIC_ENTRY` is enabled; otherwise it is an empty struct.
- Dependencies/integration: included by dispatch control and task/thread state code.
- Risks/study notes: empty-struct fallback means code must treat layout as config-dependent; direct field access outside guarded code would be invalid.
