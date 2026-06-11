# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/entry.S

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/entry.S`
- Core SH-3 low-level exception/interrupt entry code: TLB miss and page fault trampolines, register save/restore, stack switching, interrupt dispatch, and `vbr_base`. Key routines are `prepare_stack`, `save_regs`, `restore_regs`, `handle_exception`, and `handle_interrupt`.
- Depends on macros from `entry-macros.S` and shared code from `../../entry-common.S`, plus C handlers like `do_page_fault`, `do_IRQ`, and `handle_tlbmiss`. High-risk areas are banked-register/SR manipulation, delay-slot correctness, and hard-coded frame layout consumed by ptrace/signal/hibernate code.
