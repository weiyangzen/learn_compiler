# Research: sources/bpf-next/arch/riscv/kernel/crash_save_regs.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/crash_save_regs.S`
- Purpose: saves all GPRs plus key trap CSRs into a `pt_regs` image for crash handling.
- Important symbols: `riscv_crash_save_regs`.
- Dependencies: `pt_regs` offsets, CSR names.
- Integration role: used during panic/crash dump flow to snapshot the crashing CPU context.
- Risks: `PT_EPC` is set from `auipc t2,0`, i.e. current code location, not a trapped exception PC from hardware state.
- Study notes: saves `CSR_STATUS`, `CSR_TVAL`, and `CSR_CAUSE` explicitly after GPR spill.
