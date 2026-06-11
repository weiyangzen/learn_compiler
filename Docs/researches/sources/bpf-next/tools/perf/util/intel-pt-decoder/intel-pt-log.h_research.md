# Research: sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-log.h

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-log.h`
- Purpose: logging interface and convenience macros for PT decoder components.
- Important symbols: `intel_pt_log*` macro family, `x64_fmt`, `intel_pt_enable_logging`, and small inline wrappers `intel_pt_log_at()` / `intel_pt_log_to()`.
- Dependencies: compiler `__printf` annotation, fixed-width formatting support.
- Integration role: keeps logging callsites cheap when disabled and routes formatting through `intel_pt_log.c`.
- Risks: macro-based API assumes arguments are side-effect-safe; enabled logging still uses global backend state.
- Study notes: grep these macros in decoder code to find major debug checkpoints.
