# Research: sources/bpf-next/arch/x86/include/asm/thread_info.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/thread_info.h`
- Low-level per-thread state and TIF/status definitions. Defines `TOP_OF_KERNEL_STACK_PADDING`, `thread_info`, x86-specific TIF bits, context-switch work masks, stack-frame validation helper, and compat status flags like `TS_COMPAT`.
- Integration is entry/exit paths, scheduler, syscall ABI selection, speculation control, and ptrace. Risks: TIF numbering must stay aligned with assembly/users, stack-padding comments describe real entry corner cases, and `arch_within_stack_frames()` intentionally disables KMSAN checks due to raw stack walks.
