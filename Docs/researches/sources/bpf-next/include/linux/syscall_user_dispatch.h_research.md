# Research: sources/bpf-next/include/linux/syscall_user_dispatch.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/syscall_user_dispatch.h`
- Purpose: control API for syscall user dispatch, allowing tasks to selectively trap/redirect syscalls based on user-space configured regions and selectors.
- Important symbols/config: `set_syscall_user_dispatch()`, `clear_syscall_work_syscall_user_dispatch()`, and get/set config helpers. Entire feature is present only with `CONFIG_GENERIC_ENTRY`; otherwise all interfaces fail with `-EINVAL` or no-op.
- Dependencies/integration: depends on thread-info syscall-work bits and the associated type header. Used by task setup and syscall entry code.
- Risks/study notes: the feature surface is configuration-dependent and user-pointer based; callers must handle unsupported kernels cleanly. The actual selector/region semantics are defined elsewhere, not in this header.
