# Research: sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-arm64.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-arm64.c`
ARM64 equivalent of the ARM shim: `__get_dwarf_regnum_for_perf_regnum_arm64` only range-checks against `PERF_REG_ARM64_MAX` and otherwise returns the same register number.  
Integration/risk: this keeps the fast path trivial, but it encodes a strong ABI assumption that perf register numbering stays identical to DWARF numbering across toolchain/kernel changes.
