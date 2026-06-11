# Research: sources/bpf-next/arch/s390/kernel/stacktrace.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/stacktrace.c`
- Provides kernel and user stack walking for s390, including reliable kernel traces and user-mode unwinding with VDSO-frame handling.
- `arch_stack_walk()` iterates frames through the generic s390 unwinder; `arch_stack_walk_reliable()` rejects non-task stacks, pt_regs-based frames, missing return addresses, unwind errors, and rethook trampolines.
- `arch_stack_walk_user_common()` manually follows user backchains and handles the special VDSO wrapper frame layout via `stack_frame_vdso_wrapper`.
- Depends on `asm/unwind.h`, `current->mm->context.asce_limit`, `vdso_text_size()`, and perf callchain helpers.
- Integration role: backend for stacktrace consumers, perf callchains, and any generic kernel facility asking the arch to walk stacks.
- Risks/study notes: user unwinding is intentionally conservative and can stop on invalid SP/IP alignment or inaccessible memory; VDSO wrapper knowledge must match `vdso_user_wrapper.S`.
