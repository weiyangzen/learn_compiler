# Research: sources/bpf-next/tools/arch/riscv/include/uapi/asm/perf_regs.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/riscv/include/uapi/asm/perf_regs.h`
- Purpose: perf register numbering for RISC-V integer register state.
- Important symbols and deps: `enum perf_event_riscv_regs` for `PC`, ABI names (`RA`, `SP`, `A*`, `S*`, `T*`), and `PERF_REG_RISCV_MAX`.
- Integration/risk/study notes: pure ABI enum; names track the standard RISC-V calling convention rather than raw `xN` numbering.
