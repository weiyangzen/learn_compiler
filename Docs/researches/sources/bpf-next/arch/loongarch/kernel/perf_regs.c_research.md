# Research: sources/bpf-next/arch/loongarch/kernel/perf_regs.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/perf_regs.c`
Purpose: perf sample register ABI reporting and register extraction. Important symbols are `perf_reg_abi`, `perf_reg_validate`, `perf_reg_value`, and `perf_get_regs_user`. Dependencies are `struct pt_regs` and `TIF_32BIT_REGS` on 64-bit kernels. Integration role: enables PERF_SAMPLE_REGS_USER / callchain consumers to interpret LoongArch register sets. Study note: only PC is special-cased; other indices directly map to `regs[]`.
