# Research: sources/bpf-next/include/linux/stackdepot.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/stackdepot.h`
- Purpose / key symbols / deps: stack trace deduplication API. Defines `depot_stack_handle_t`, handle bit layout, pool sizing constants, optional internal `stack_record`/`handle_parts` under `CONFIG_STACKDEPOT`, init paths, save/fetch/print/put APIs, and extra-bit helpers.
- Integration / risks / study notes: important visible design points are optional refcounting via `STACK_DEPOT_FLAG_GET`, early-vs-late init paths, and handle bit stealing for user metadata. Risks are context-sensitive allocation rules (`STACK_DEPOT_FLAG_CAN_ALLOC`), handle 0 meaning failure, and refcount leaks/overflow if `put` does not match `GET`.
