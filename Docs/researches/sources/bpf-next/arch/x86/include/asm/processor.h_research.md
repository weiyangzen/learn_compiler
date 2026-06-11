# Research: sources/bpf-next/arch/x86/include/asm/processor.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/processor.h`
- Core x86 CPU/thread/TSS header. Defines `cpuinfo_topology`, `cpuinfo_x86`, `x86_hw_tss`, `thread_struct`, per-CPU TSS/IRQ stack state, boot CPU globals, CR3 helpers, prefetch helpers, stack-top macros, mitigation enums, and many early CPU init / context-switch declarations.
- Heavy integration hub for entry code, scheduler, MMU, FPU, paravirt, syscall entry, and mitigation code; configuration splits are extensive (`CONFIG_X86_32/64`, `CONFIG_PARAVIRT_XXL`, `CONFIG_CPU_SUP_AMD`, `CONFIG_X86_USER_SHADOW_STACK`). Risk/study points: layout-sensitive structs (`__randomize_layout`, packed TSS), ABI-like stack/TSS offsets used by assembly, and subtle semantics around `sp0`, `current_top_of_stack()`, I/O bitmap limits, and mitigation helpers such as `weak_wrmsr_fence()`.
