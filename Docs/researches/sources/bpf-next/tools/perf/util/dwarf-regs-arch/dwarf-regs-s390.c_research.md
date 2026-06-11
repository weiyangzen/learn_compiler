# Research: sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-s390.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-s390.c`
s390 uses a sparse translation table because perf and DWARF numbering differ for FP/mask/PC registers; `__get_dwarf_regnum_for_perf_regnum_s390` special-cases perf reg 0 and otherwise maps through `dwarf_s390_regnums`.  
Risk/study notes: the table is straightforward but uses zero as “unmapped” for every non-special-cased entry and also checks `perf_regnum > ARRAY_SIZE(...)` instead of `>=`, so the top invalid index is an obvious edge case.
