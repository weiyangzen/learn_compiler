# Research: sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-csky.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-csky.c`
C-SKY has real architecture-specific logic: ABI-v1/v2 DWARF register-name tables (`csky_dwarf_regs_table_abiv1/abiv2`), reverse lookup by name (`__get_csky_regnum`), string lookup by DWARF index (`__get_csky_regstr`), and perf-reg to DWARF-reg translation keyed by `EF_CSKY_ABIV2`; it depends on the C-SKY ELF flags and UAPI perf register definitions.  
Risk/study notes: many mappings are intentionally missing (`TODO` entries), the perf-reg translator uses `0` as both a valid DWARF register and an invalid sentinel, and its bounds check uses `>` instead of `>=`, so valid zero-mapped registers and the last out-of-range index are both fragile spots.
