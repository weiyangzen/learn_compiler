# Research: sources/bpf-next/arch/powerpc/perf/perf_regs.c

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/perf_regs.c`
- Purpose: maps PowerPC `pt_regs` and PMU SPR state into perf sample register accessors.
- Important symbols/config: `PERF_REG_EXTENDED_MASK`, `pt_regs_offset[]`, `perf_reg_value()`, `perf_reg_validate()`, and `get_ext_regs_value()` for PMC/MMCR/SIAR/SDAR/SIERx.
- Dependencies: uses `struct pt_regs`, perf register ABI constants, PMU helper `get_pmcs_ext_regs()`, and SPR accessors.
- Integration role: enables perf sampled register capture, including architecture-specific extended PMU registers when supported.
- Risks: `PERF_REG_POWERPC_SIER` and `PERF_REG_POWERPC_MMCRA` are multiplexed through saved `dar`/`dsisr` slots in `pt_regs_offset[]`; correctness depends on the interrupt path having saved those values as documented elsewhere.
- Study notes: POWER10/31 support is activated by setting `PERF_REG_EXTENDED_MASK` in the PMU init path, not here.
