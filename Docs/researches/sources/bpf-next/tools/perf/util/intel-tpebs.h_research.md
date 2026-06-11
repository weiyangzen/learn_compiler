# Research: sources/bpf-next/tools/perf/util/intel-tpebs.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/intel-tpebs.h`
Public TPEBS control surface: mode enum (`MEAN/MIN/MAX/LAST`), global enable/mode variables, and `evsel` hooks for open/read/close. This header defines the feature boundary used by other perf code to treat TPEBS as an alternate counting backend. Risk is low; semantics depend entirely on the `.c` implementation’s singleton behavior.
