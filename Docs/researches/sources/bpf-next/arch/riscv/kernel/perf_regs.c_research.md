# Research: sources/bpf-next/arch/riscv/kernel/perf_regs.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/perf_regs.c`
- Purpose: exposes pt_regs values to perf sample register capture.
- Important symbols: `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, `perf_get_regs_user()`.
- Dependencies: perf register ABI enums, pt_regs layout.
- Integration role: architecture backend for `PERF_SAMPLE_REGS_USER`.
- Risks: only validates mask shape, not per-register availability beyond array bounds.
- Study notes: ABI is hardwired by XLEN: 64-bit kernels report `PERF_SAMPLE_REGS_ABI_64`, else 32.
