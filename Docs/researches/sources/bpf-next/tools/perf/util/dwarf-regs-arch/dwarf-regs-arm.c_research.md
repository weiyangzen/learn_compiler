# Research: sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-arm.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-arm.c`
Minimal ARM mapping shim: `__get_dwarf_regnum_for_perf_regnum_arm` validates `perf_regnum` against `PERF_REG_ARM_MAX` and returns it unchanged, implying perf and DWARF numbering are treated as identical for this architecture.  
Integration/risk: it is pure translation glue used by generic register/DWARF code; any divergence between kernel `perf_regs.h` numbering and DWARF numbering would break silently because there is no translation table or feature gating beyond the bounds check.
