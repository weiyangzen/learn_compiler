# Research: sources/bpf-next/arch/x86/include/asm/unwind.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/unwind.h`
Purpose: core x86 kernel stack-unwinding state and interfaces for ORC, frame-pointer, or minimal unwinders.

Important symbols/configuration: `struct unwind_state` is config-shaped: ORC stores `sp/bp/ip/regs`, frame-pointer mode stores `bp/orig_sp/next_bp`, and the fallback stores just `sp`. Public helpers include `unwind_start()`, `unwind_next_frame()`, `unwind_get_return_address()`, `unwind_get_entry_regs()`, and ORC module init hooks. `READ_ONCE_TASK_STACK` suppresses KASAN checks when reading another task’s stack.

Dependencies/integration: depends on scheduler task structs, ftrace graph tracing, rethook, ptrace/stacktrace types, and unwind backend configuration. This is the central contract between unwind backends and stack consumers.

Risks/study notes: return addresses may be rewritten by both ftrace graph and rethook, so `unwind_recover_ret_addr()` is required for truthful backtraces. Cross-CPU stack reads are explicitly treated as racy enough to bypass normal KASAN checking. `unwind_done()` is keyed on `STACK_TYPE_UNKNOWN`, not a separate boolean.
