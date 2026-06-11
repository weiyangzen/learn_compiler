# Research: sources/bpf-next/arch/sh/kernel/process_32.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/process_32.c`
- Purpose: SH32 process/thread routines: register dump, userspace thread start, thread flush, `copy_thread()`, `__switch_to()`, and wait-channel lookup.
- Integration: kernel-thread creation uses `ret_from_kernel_thread`; normal fork uses `ret_from_fork`; switch code restores banked kernel register context and may eagerly restore FPU state. Risk/study: `copy_thread()` mixes user, kernel-thread, DSP, TLS, and FPU setup in one path, so this is a key fork ABI file.
