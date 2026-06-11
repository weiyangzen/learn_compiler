# Research: sources/bpf-next/arch/powerpc/kernel/entry_32.S

Source group: `group-000819-b0a3fb2b2482`
Grouped report: `Docs/researches/groups/group-000819-b0a3fb2b2482_research.md`

## `sources/bpf-next/arch/powerpc/kernel/entry_32.S`
- Purpose: 32-bit PowerPC low-level syscall/exception entry, return, and special exception-level unwind paths.
- Important symbols: `prepare_transfer_to_handler`, `transfer_to_syscall`, `ret_from_syscall`, `fast_exception_return`, `interrupt_return`, `ret_from_fork`, `ret_from_kernel_user_thread`, `start_kernel_thread`, plus BookE return paths `ret_from_crit_exc`, `ret_from_debug_exc`, `ret_from_mcheck_exc`.
- Configuration/dependencies: heavily gated by `CONFIG_PPC_BOOK3S_32`, `CONFIG_PPC_E500`, `CONFIG_PPC_KUEP`, `CONFIG_BOOKE`, `CONFIG_44x`, `CONFIG_PPC_47x`; depends on stack-frame/PT-regs offsets and SPR conventions.
- Integration role: establishes the ABI-critical save/restore sequence around `system_call_exception`, `syscall_exit_prepare`, interrupt exit helpers, KUEP segment protection, and `rfi`-based return to user/kernel.
- Risks: correctness depends on exact ordering around SRR0/SRR1 writes and `rfi`; comments call out page-size placement constraints and delicate stack-marker clearing for unwinders; BookE return code must restore extra xSRR/MMU state correctly.
- Study notes: fast/slow syscall exit is selected by `syscall_exit_prepare`; PPC_47x optionally flushes icache on exit; kernel interrupt return includes special handling for emulated stack-store-with-update sequences.
