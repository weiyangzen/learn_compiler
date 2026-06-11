# Research: sources/bpf-next/arch/mips/kernel/perf_regs.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/perf_regs.c`
Purpose: Exposes MIPS register sampling support for perf user/kernel register capture.

Important symbols/configuration: `perf_reg_abi`, `perf_reg_validate`, `perf_reg_value`, `perf_get_regs_user`. `CONFIG_32BIT` vs 64-bit decides ABI selection, with `TIF_32BIT_REGS` used on 64-bit kernels.

Dependencies/integration: Uses `struct pt_regs`, perf register enum constants (`PERF_REG_MIPS_*`), and current task register frame via `task_pt_regs(current)`.

Risks: Only a subset of GPRs plus PC is exposed; invalid indices only warn and return 0. Sign-extension is intentional for 32-bit values returned as `u64`.

Study notes: Small file, but ABI distinction matters for mixed 32/64-bit user processes.
