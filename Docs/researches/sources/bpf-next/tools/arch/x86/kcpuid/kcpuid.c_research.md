# Research: sources/bpf-next/tools/arch/x86/kcpuid/kcpuid.c

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/kcpuid/kcpuid.c`
- CPUID enumeration and decode tool. It models CPUID hierarchically with `bits_desc`, `reg_desc`, `subleaf`, `cpuid_func`, and `cpuid_range`; gathers raw leaves via `__cpuid_count`; parses `cpuid.csv` into per-register bit descriptions; and prints either raw data or annotated feature/field output.
- Depends on `<cpuid.h>`, libc option parsing, and external CSV metadata. Important behaviors are the hard-coded `has_subleafs()` list, `setup_cpuid_range()` heuristics for subleaf counts, `parse_line()` attaching descriptions to already-probed leaves, and `show_info()` mode selection.
- Risks/study notes: CSV parsing is intentionally simple and format-fragile; supported subleaf enumeration is heuristic rather than universally architectural; descriptions are skipped for unsupported/all-zero leaves; memory is accumulated for process lifetime without teardown. Best studied as probe phase, metadata phase, then render phase.
