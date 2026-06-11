# Research: sources/bpf-next/arch/mips/include/uapi/asm/perf_regs.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/perf_regs.h`
- UAPI enumeration of MIPS register indices for perf sample register capture.
- Covers `PC` and GPRs `R1..R31`, with `PERF_REG_MIPS_MAX`.
- Study note: tooling ABI for perf record/report and unwinding consumers.
