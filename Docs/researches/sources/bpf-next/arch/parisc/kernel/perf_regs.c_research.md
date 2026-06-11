# Research: sources/bpf-next/arch/parisc/kernel/perf_regs.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/perf_regs.c`
- Purpose/integration: PA-RISC perf register accessor used by `perf_event` register sampling; maps `struct pt_regs` into the perf ABI, validates user masks, selects 32-bit vs 64-bit sample ABI, and fills `struct perf_regs` for the current task.
- Key symbols/deps/risks/study notes: `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, `perf_get_regs_user()` depend on `linux/perf_*` and `asm/ptrace.h`; `REG_RESERVED` rejects bits outside `PERF_REG_PARISC_MAX`. Visible risk: `PERF_REG_PARISC_IAOQ0 ... IAOQ1` returns `regs->iasq[...]` instead of `regs->iaoq[...]`, which looks like a real register mapping bug; `perf_get_regs_user()` ignores its `regs` parameter and always uses `task_pt_regs(current)`.
