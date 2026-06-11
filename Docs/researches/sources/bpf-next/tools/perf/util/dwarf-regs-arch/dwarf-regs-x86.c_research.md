# Research: sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-x86.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-x86.c`
x86 holds both textual and perf-reg mappings: `i386_regidx_table`/`x86_64_regidx_table` translate `%reg` names to DWARF numbers, `get_regnum` enforces a leading `%`, and the `__get_dwarf_regnum_for_perf_regnum_*` tables map perf sample register slots to DWARF indices; it also uses `DWARF_REG_PC` for textual `ip/rip/eip`.  
Risk/study notes: the x86-64 name table contains a suspicious `{"edx", 3}` entry in the RBX group, the perf-reg tables share the same `0`-as-sentinel and `>` vs `>=` edge behavior as other sparse mappers, and textual PC handling is intentionally distinct from the regular DWARF register index tables.
