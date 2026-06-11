# Research: sources/bpf-next/arch/x86/include/asm/sigframe.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/sigframe.h`
- Defines x86 signal frame layouts for ia32, x86-64, and x32 ABIs: `sigframe_ia32`, `rt_sigframe_ia32`, `rt_sigframe`, `ucontext_x32`, `rt_sigframe_x32`.
- Integration is signal delivery/return ABI. Risks: layout is user-visible and tightly tied to compat emulation and FP-state placement; comments explain intentional preserved padding/offsets for legacy apps.
