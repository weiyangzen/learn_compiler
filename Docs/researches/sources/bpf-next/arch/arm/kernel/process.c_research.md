# Research: sources/bpf-next/arch/arm/kernel/process.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/process.c`
- Purpose: central ARM process/thread/idle/register-display support plus sigpage/vDSO mapping setup.
- Important symbols/config: idle hooks `arch_cpu_idle*`, register dumpers `__show_regs()`/`show_regs()`, thread lifecycle `exit_thread()`, `flush_thread()`, `copy_thread()`, wait-channel lookup `__get_wchan()`, sigpage install path `arch_setup_additional_pages()`.
- Dependencies: TLS, HW breakpoints, thread notifier chain, VDSO install, gate-vma support, task stack/unwind helpers.
- Integration role: initializes child kernel/user context on fork, clears debug/FP/TLS state on exec-like transitions, exposes vectors page naming, and maps signal return page plus VDSO into user mm.
- Risks: `copy_thread()` must preserve ABI/TLS semantics for both user threads and kernel threads; register dumps expose raw memory pointed to by r0-r12 via `mem_dump_obj()`.
- Study notes: gate VMA only exists with `CONFIG_KUSER_HELPERS`; sigpage address gets randomized relative to user stack.
