# Research: sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-powerpc.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-powerpc.c`
PowerPC combines instruction decoding and register translation: helper macros extract D/DS/X-form fields, `get_powerpc_regs` populates `annotated_op_loc` for source/target/offset analysis, and `__get_dwarf_regnum_for_perf_regnum_powerpc` maps selected perf regs to DWARF numbers via a sparse table.  
Risk/study notes: several perf registers remain unimplemented, X-form offset handling is explicitly missing, and the sparse-table translator uses `0` as a sentinel with only a partial special-case for reg 0 plus a `>` rather than `>=` bounds check, so edge-index handling is brittle.
