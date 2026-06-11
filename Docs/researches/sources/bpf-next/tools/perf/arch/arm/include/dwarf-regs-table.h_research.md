# Research: sources/bpf-next/tools/perf/arch/arm/include/dwarf-regs-table.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/include/dwarf-regs-table.h`
- Purpose: DWARF register-name table fragment for ARM.
- Important symbols: `arm_regstr_tbl[]` under `DEFINE_DWARF_REGSTR_TABLE`.
- Dependencies: included textually by `perf/util/dwarf-regs.c`.
- Integration role: human-readable register rendering for unwind/debug output.
- Risks/study notes: only 16 core regs are named; table size must match consumer expectations.
