# Research: sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-loongarch.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-loongarch.c`
LoongArch uses the same model as ARM/ARM64: `__get_dwarf_regnum_for_perf_regnum_loongarch` just checks `PERF_REG_LOONGARCH_MAX` and returns the perf register number as the DWARF number.  
Integration/risk: it is low-complexity translation glue, but it assumes long-term identity between kernel perf numbering and DWARF numbering.
