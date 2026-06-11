# Research: sources/elfutils/backends/x86_64_initreg_sample.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/x86_64_initreg_sample.c`
- Purpose: Adds perf-event sample register support for x86-64 stack unwinding.
- Key symbols: `x86_64_sample_sp_pc` derives SP/PC positions using `generic_sample_sp_pc` with backend indices 7 and 16. `x86_64_sample_perf_regs_mapping` delegates to shared `x86_sample_perf_regs_mapping` when Linux perf headers are available; otherwise it reports unsupported.
- Dependencies/integration/risks: Depends on Linux perf ABI and shared helper `x86_initreg_sample.c`. Integration role is mapping `perf_event` samples into elfutils DWARF register space. Risk is subtle index coupling to `x86_64_initreg.c`; comment explicitly warns those indices must stay aligned.
