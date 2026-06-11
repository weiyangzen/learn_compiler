# Research: sources/bcc/examples/cpp/pyperf/PyPerf.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/pyperf/PyPerf.cc`
- Purpose: CLI front-end for the Python profiler example.
- Important symbols/deps: hand-rolled argument parsing for sample rate, duration, verbosity, and booleans controlling output fields; initializes `PyPerfUtil`, configures logging, and uses `PyPerfDefaultPrinter` as the reporting sink.
- Integration/risk/study: orchestration is intentionally small and delegates profiling to other `pyperf` components; parsing is simple but positional and unforgiving, so user-facing robustness is limited.
