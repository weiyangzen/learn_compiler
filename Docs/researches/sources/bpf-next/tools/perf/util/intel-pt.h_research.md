# Research: sources/bpf-next/tools/perf/util/intel-pt.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/intel-pt.h`
Small public interface for Intel PT support in perf. The enum defines the packed AUXTRACE metadata layout consumed by `intel_pt_process_auxtrace_info()`, so these indices are effectively a binary contract between recording and decode sides. Exposed entry points are recording init, AUXTRACE info processing, and PMU default config setup. Risk is mostly compatibility: changing enum order or meanings would break decode of recorded PT metadata.
