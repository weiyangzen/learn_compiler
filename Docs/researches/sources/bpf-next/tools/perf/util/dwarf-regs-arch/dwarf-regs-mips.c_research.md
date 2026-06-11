# Research: sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-mips.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-mips.c`
MIPS is mostly identity-mapped except for PC: `__get_dwarf_regnum_for_perf_regnum_mips` remaps `PERF_REG_MIPS_PC` to DWARF register `37`, then returns the raw perf register number for all other in-range registers.  
Integration/risk: the special-case highlights that MIPS numbering is not fully identity-based; if additional MIPS perf registers diverge from DWARF, this implementation will lag because only PC is translated explicitly.
