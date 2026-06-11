# Research: sources/bpf-next/arch/arm64/kernel/perf_regs.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/perf_regs.c`
Purpose: expose arm64 register state to perf sampling, including compat-task quirks and optional SVE vector-granule reporting. Important symbols are `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, `perf_get_regs_user()`, and helper `perf_ext_regs_value()` for `PERF_REG_ARM64_VG`. Dependencies include `pt_regs`, compat mode handling, and SVE task vector-length APIs. Integration role: translates sampled trap state into the perf register ABI consumed by userspace tools. Risks are ABI-compat oddities for 32-bit tasks inspected by 64-bit consumers, and feature-conditional extended-register masks. Study notes: the long comment in `perf_reg_value()` is the key to understanding the odd SP/LR/PC mapping for compat tasks.
