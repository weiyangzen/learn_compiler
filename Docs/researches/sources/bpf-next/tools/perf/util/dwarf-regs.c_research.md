# Research: sources/bpf-next/tools/perf/util/dwarf-regs.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/dwarf-regs.c`
Generic dispatcher for DWARF register naming/lookup: `get_dwarf_regstr`, `get_dwarf_regnum`, and `get_dwarf_regnum_for_perf_regnum` fan out on ELF `e_machine` and sometimes `e_flags`, using arch-provided register tables plus per-arch helpers, while `get_libdw_frame_nregs` caps lookups to what libdw frame code supports.  
Risk/study notes: `get_dwarf_regnum` duplicates and trims `regname` but accidentally passes the original `name` into the arch-specific backends, so the normalization step is effectively unused, and support coverage is asymmetric across `get_dwarf_regstr`, textual lookup, and perf-reg lookup.
