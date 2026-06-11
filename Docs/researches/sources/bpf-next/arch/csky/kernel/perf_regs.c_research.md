# Research: sources/bpf-next/arch/csky/kernel/perf_regs.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/perf_regs.c`
Maps `pt_regs` to perf’s register-sampling ABI. `perf_reg_value` indexes the raw register array as `u32`, `perf_reg_validate` rejects empty/reserved masks, `perf_reg_abi` always returns 32-bit ABI, and `perf_get_regs_user` exposes current task regs. Integration is narrow but ABI-sensitive; it assumes enum order matches memory layout exactly.
