# Research: sources/bpf-next/arch/x86/kernel/signal_32.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/signal_32.c`
- Purpose: 32-bit and IA32-compat signal frame setup/restore, including legacy `sigreturn` and `rt_sigreturn`, 32-bit sigcontext ABI marshaling, and compat `siginfo` ABI validation.
- Important symbols/config: `ia32_restore_sigcontext()`, `ia32_setup_frame()`, `ia32_setup_rt_frame()`, `SYSCALL32_DEFINE0(sigreturn)`, `SYSCALL32_DEFINE0(rt_sigreturn)`; `CONFIG_IA32_EMULATION` alters segment reload and compat types.
- Dependencies: compat user accessors, FPU restore/save helpers, VDSO return stubs, segment register helpers (`loadsegment`, `load_gs_index`), altstack compat helpers.
- Integration role: provides the 32-bit half of x86 signal ABI, called from common signal code when handling native x86_32 or 64-bit compat tasks.
- Risks/study notes: segment selector handling is ABI-sensitive and FRED-aware via `fixup_rpl()`; embedded return-code stubs are mostly historical but still exposed to debuggers; dense `static_assert`s protect siginfo size/alignment/offset ABI and flag any incompatible struct drift.
