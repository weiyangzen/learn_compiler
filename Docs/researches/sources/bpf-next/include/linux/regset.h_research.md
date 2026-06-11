# Research: sources/bpf-next/include/linux/regset.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regset.h`
Purpose: architecture-neutral interface for exposing per-thread register sets to ptrace/core-dump code. It defines buffer helpers, regset callback types, regset descriptors, and view selection.

Important symbols/config: `struct membuf` with `membuf_zero/write/store`, `struct user_regset`, `struct user_regset_view`, and callback typedefs (`active`, `regset_get`, `set`, `writeback`). Copy helpers `user_regset_copyin()` and `copy_regset_from_user()` enforce the core alignment/offset contract.

Dependencies/integration: depends on `task_struct`, ELF note conventions, `uaccess`, and architecture-specific implementations of `task_user_regset_view()` and regset callbacks. Core dump/ptrace code uses `core_note_type`/`core_note_name` and `USER_REGSET_NOTE_TYPE()` to serialize ABI-visible register data.

Risks/study notes: comments explicitly limit safe targets to current or fully stopped/traced tasks. This is ABI-sensitive code; padding/default-state behavior matters for backward compatibility.
