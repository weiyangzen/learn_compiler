# Research: sources/bpf-next/arch/arm/kernel/perf_regs.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/perf_regs.c`
- Purpose: exposes ARM register sampling metadata for perf.
- Important symbols/config: `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, `perf_get_regs_user()`, `REG_RESERVED`.
- Dependencies: `struct pt_regs`, perf register ABI enums.
- Integration role: validates requested register masks and tells perf how to read register slots and tag the sample ABI.
- Risks: ABI is fixed to 32-bit; invalid indices only WARN and return zero.
- Study notes: `perf_get_regs_user()` ignores the passed-in `regs` and points at `task_pt_regs(current)`.
