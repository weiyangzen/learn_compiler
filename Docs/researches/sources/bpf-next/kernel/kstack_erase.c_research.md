# Research: sources/bpf-next/kernel/kstack_erase.c

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/kstack_erase.c`
Purpose: STACKLEAK/KSTACK_ERASE support that poisons the used portion of a task’s kernel stack before returning to userspace, reducing disclosure of residual stack data.

Important symbols/configuration:
- Runtime disable path under `CONFIG_KSTACK_ERASE_RUNTIME_DISABLE`: static key `stack_erasing_bypass`, sysctl `kernel/stack_erasing`.
- Core erasure: `__stackleak_poison()`, `__stackleak_erase()`.
- Public entry points: `stackleak_erase()`, `stackleak_erase_on_task_stack()`, `stackleak_erase_off_task_stack()`.
- Stack-depth tracking hook: `__sanitizer_cov_stack_depth()` updates `current->lowest_stack`.

Dependencies:
- Uses `stackleak_task_{low,high}_bound()`, `stackleak_find_top_of_poison()`, `on_thread_stack()`, and task fields such as `lowest_stack`.
- Exports `__sanitizer_cov_stack_depth` for compiler/sanitizer instrumentation.

Integration role:
- Runtime mitigation called from entry/exit paths; the coverage hook tracks low-water stack usage during syscall/kernel execution.

Risks:
- Correctness depends on stack-context assumptions: on-task-stack path must not poison active frames.
- Runtime disabling uses static branching; callers must tolerate the fast no-op.
- `BUILD_BUG_ON` couples config values `CONFIG_KSTACK_ERASE_TRACK_MIN_SIZE` and `KSTACK_ERASE_SEARCH_DEPTH`.

Study notes:
- The distinction between erasing on the task stack and on a separate entry stack is central to safety.
