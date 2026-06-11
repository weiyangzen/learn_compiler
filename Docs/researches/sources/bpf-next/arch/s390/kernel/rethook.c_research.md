# Research: sources/bpf-next/arch/s390/kernel/rethook.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/rethook.c`
Purpose: s390 arch support for generic `rethook`, implemented by replacing a function’s return address with a trampoline and later restoring the real return target.

- `arch_rethook_prepare()` records the original return address (`gprs[14]`) and frame (`gprs[15]`) in `struct rethook_node`, then rewrites `gprs[14]` to `arch_rethook_trampoline`.
- `arch_rethook_fixup_return()` restores the corrected return address into `gprs[14]`.
- `arch_rethook_trampoline_callback()` passes control to `rethook_trampoline_handler(regs, regs->gprs[15])`, so the stack/frame register is the arch-specific callback context.
- `NOKPROBE_SYMBOL` is applied to all relevant symbols, preventing recursive instrumentation of the trampoline path itself.
- Risks: correctness depends on s390 calling convention using GPR14 as return address and GPR15 as frame/stack anchor.
