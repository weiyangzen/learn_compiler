# Research: sources/bpf-next/arch/riscv/kernel/probes/rethook.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/probes/rethook.c`
- Purpose: architecture adapter from generic rethook to RISC-V register state.
- Important symbols: `arch_rethook_trampoline_callback()`, `arch_rethook_prepare()`.
- Dependencies: generic `rethook_trampoline_handler()`, pt_regs frame/RA layout.
- Integration role: captures original return address/frame and redirects `ra` to the trampoline.
- Risks: frame tracking assumes `regs->s0` is the relevant frame pointer.
- Study notes: callback returns the address the trampoline should finally jump to.
