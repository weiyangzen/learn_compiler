# Research: sources/bcc/examples/cpp/pyperf/PyPerfUtil.h

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/cpp/pyperf/PyPerfUtil.h`
- Purpose: public interface for the pyperf utility class.
- Key symbols/config: `PyPerfResult` enum encodes init/profile failure points; stores `ebpf::BPF`, accumulated `samples_`, sample/loss counters, and an `initCompleted_` guard.
- Integration/risk/study notes: `init()` is required before `profile()`; symbolization and PID targeting remain private implementation details.
