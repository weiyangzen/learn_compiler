# Research: sources/bpf-next/arch/riscv/kernel/probes/rethook_trampoline.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/probes/rethook_trampoline.S`
- Purpose: assembly trampoline entered on hooked function return, saving full integer register state, invoking the C callback, then resuming at the returned address.
- Important symbols: `arch_rethook_trampoline`, save/restore macros.
- Dependencies: `pt_regs` layout, callback symbol from `rethook.c`.
- Integration role: runtime control-transfer point installed into `regs->ra` by `arch_rethook_prepare()`.
- Risks: only `ra` is replaced after callback; all other registers are restored from the saved frame. Stack layout must match `pt_regs`.
- Study notes: this is effectively a synthetic trap frame built on the task stack for return-hook processing.
