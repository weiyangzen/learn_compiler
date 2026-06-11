# Research: sources/bpf-next/tools/perf/tests/shell/test_intel_pt.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_intel_pt.sh`
Large exclusive suite for Intel PT covering sideband MMAPs, per-thread tracking, jitdump injection, packet filtering, branch disable, CYC, AUX sample mode, kernel trace, virtual LBR, power/event trace, TNT disable, pipe mode, and pause/resume AUX actions. It builds helper workloads in C, parses verbose logs with generated awk and Python scripts, and tracks aggregated pass/skip/fail counts. Dependencies are `intel_pt//` PMU support, many capability files under `/sys/bus/event_source/devices/intel_pt/caps`, optional libpython/libelf, and assorted repo headers/scripts. Integration role is the main hardware-feature validation suite for Intel PT recording and decode workflows. Risks/study notes: very broad environment surface, heavy reliance on temp artifacts, and a lot of feature gating via sysfs caps.
