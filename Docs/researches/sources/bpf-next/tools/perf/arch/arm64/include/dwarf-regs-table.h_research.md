# Research: sources/bpf-next/tools/perf/arch/arm64/include/dwarf-regs-table.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/include/dwarf-regs-table.h`
- Purpose: DWARF register-name table fragment for arm64.
- Important symbols: `aarch64_regstr_tbl[]` under `DEFINE_DWARF_REGSTR_TABLE`.
- Dependencies: textual inclusion by common dwarf-regs code.
- Integration role: register-name rendering for unwind/debug features.
- Risks/study notes: names only general-purpose regs plus LR/SP.
