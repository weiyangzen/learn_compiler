# Research: sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_riscv.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_riscv.c`
- Purpose: RISC-V register backend.
- Important symbols: `__perf_reg_mask_riscv`, `__perf_reg_name_riscv`, `__perf_reg_ip_riscv`, `__perf_reg_sp_riscv`.
- Dependencies/integration: static enum-to-name mapping.
- Risks/study notes: simple backend; unknown IDs are delegated upward to generic debug/fallback handling.
