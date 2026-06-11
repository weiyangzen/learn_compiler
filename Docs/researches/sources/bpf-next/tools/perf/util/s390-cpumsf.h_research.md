# Research: sources/bpf-next/tools/perf/util/s390-cpumsf.h

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/s390-cpumsf.h`
- Purpose: public declarations for s390 cpumsf recording/report integration.
- Important symbols: `s390_cpumsf_recording_init()` and `s390_cpumsf_process_auxtrace_info()`.
- Dependencies/config: forward declarations only.
- Integration role: bridge between generic auxtrace/PMU code and s390-specific implementation.
- Risks: header exposes recording init but implementation is not in this snippet, so consumers must link the broader s390 support set.
- Study notes: minimal surface suggests most logic stays private in the `.c` file.
