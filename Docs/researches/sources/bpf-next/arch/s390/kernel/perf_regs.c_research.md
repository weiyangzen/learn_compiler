# Research: sources/bpf-next/arch/s390/kernel/perf_regs.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/perf_regs.c`
Purpose: implements perf register-sampling accessors and validation for s390.

- `perf_reg_value()` maps perf register indices to `pt_regs` GPRs, user FP/vector-backed FP registers (`current->thread.ufpu.vxrs`), PSW mask, and PC. Kernel-mode FP register reads are suppressed to `0`.
- `perf_reg_validate()` rejects empty masks and masks touching bits above `PERF_REG_S390_MAX`.
- `perf_reg_abi()` always returns `PERF_SAMPLE_REGS_ABI_64`, so the ABI presented to perf userspace is fixed 64-bit.
- `perf_get_regs_user()` uses `task_pt_regs(current)` instead of the passed interrupt regs, and saves user FPU state only for user-mode tasks before exposing regs to perf.
- Risks: FP register extraction depends on the ufpu/vxrs storage format and only exposes meaningful FP values for user contexts.
