# Research: sources/bpf-next/arch/powerpc/kernel/interrupt_64.S

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/interrupt_64.S`
Purpose: 64-bit assembly entry/exit machinery for syscalls and interrupt returns, including SCV/sc paths, restart sections for soft-masked interrupts, and fast return paths.

Important symbols/configuration: `system_call_vectored` macro builds SCV syscall entry/exit variants; `system_call_common[_real]` handles classic syscall entry; `interrupt_return_macro` emits `interrupt_return_srr` and `interrupt_return_hsrr`; restart points are annotated with `SOFT_MASK_TABLE` and `RESTART_TABLE`; `DEBUG_SRR_VALID` optionally checks hardware SRRs against saved frame state. `CONFIG_PPC_BOOK3S`, `CONFIG_INTERRUPT_SANITIZE_REGISTERS`, `CONFIG_PPC_IRQ_SOFT_MASK_DEBUG`, and CPU feature fixups alter emitted paths.

Dependencies/integration: calls C helpers such as `system_call_exception`, `syscall_exit_prepare`, `interrupt_exit_user_prepare`, `interrupt_exit_kernel_prepare`, and restart helpers from `interrupt.c`; relies on PACA fields like `PACAIRQHAPPENED`, `PACAIRQSOFTMASK`, `PACA_EXIT_SAVE_R1`, and SRR-valid bytes.

Risks: restart correctness depends on assembly atomicity around PACA soft-mask/hard-disable state; user/kernel exit paths differ subtly in register restore policy and whether full GPR restore is required; SRR-valid clearing before `_MSR` mutation prevents stale debug warnings and wrong returns.

Study notes: read one path end-to-end first (`system_call_common` entry to `.Lsyscall_exit`), then compare with SCV and interrupt return macros; the restart sections are central to how soft-masked pending interrupts are made safe without losing return context.
