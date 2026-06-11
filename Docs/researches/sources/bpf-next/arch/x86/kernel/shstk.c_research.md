# Research: sources/bpf-next/arch/x86/kernel/shstk.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/shstk.c`
- Purpose: user shadow stack management for Intel CET, including enable/disable paths, signal-frame support, mapping syscall, clone/fork handling, and `arch_prctl`-style control.
- Important symbols/config: `ARCH_SHSTK_SHSTK`, `ARCH_SHSTK_WRSS`, `MSR_IA32_PL3_SSP`, `MSR_IA32_U_CET`, `SHSTK_DATA_BIT`, `SYSCALL_DEFINE3(map_shadow_stack)`, `shstk_prctl()`.
- Dependencies: CET CPU feature checks, FPU/MSR save-load discipline (`fpregs_lock_and_load()`), VMA shadow-stack support (`vm_mmap_shadow_stack()`), user access helpers like `write_user_shstk_64()`.
- Integration role: ties CET state into task lifetime (`reset_thread_features()`, `shstk_alloc_thread_stack()`, `shstk_free()`), signal delivery/return (`setup_signal_shadow_stack()`, `restore_signal_shadow_stack()`), and userspace memory mapping ABI.
- Risks/study notes: many paths assume strict SSP alignment and userspace address validity; `CLONE_VFORK` intentionally suppresses ownership/freeing; shadow-stack signal tokens use tagged data to prevent misinterpretation as return addresses; WRSS is gated on SHSTK being enabled.
