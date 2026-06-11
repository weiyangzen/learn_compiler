# Research: sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-riscv.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-riscv.c`
RISC-V again uses the trivial mapping form: `__get_dwarf_regnum_for_perf_regnum_riscv` range-checks against `PERF_REG_RISCV_MAX` and returns the same number.  
Integration/risk: useful as a baseline, but it hard-codes the assumption that perf and DWARF register spaces remain aligned.
