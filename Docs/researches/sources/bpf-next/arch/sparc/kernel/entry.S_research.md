# Research: sources/bpf-next/arch/sparc/kernel/entry.S

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/entry.S`
Purpose: primary SPARC32 low-level trap, interrupt, syscall, FPU save/load, delay, and special handler assembly. Important symbols: `SAVE_ALL`/`RESTORE_ALL` consumers, `real_irq_entry`, `bad_instruction`, `mna_handler`, `linux_sparc_syscall`, `ret_sys_call`, `fpsave`, `fpload`, `__udelay`, `__ndelay`, SMP IPI entry points, and many patch sites (`flush_patch_*`, `patch_handler_irq`). Dependencies: trap-table stubs, `thread_info` offsets, C handlers declared in `entry.h`/`kernel.h`, architecture macros. Integration role: this is the central bridge from hardware traps into C logic, including syscall dispatch, IRQ dispatch, window flushing, and CPU-family-specific interrupt handling. Risks/study notes: many paths are self-modified/patched at boot, so line-by-line behavior depends on CPU/window count; several routines assume exact stack/register layouts and are ABI-critical.
