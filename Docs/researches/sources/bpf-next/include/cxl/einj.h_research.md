# Research: sources/bpf-next/include/cxl/einj.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/cxl/einj.h`
CXL error-injection interface with config-gated real functions or `-ENXIO` stubs. Exposed operations are showing available error types, injecting endpoint/RCH errors, and checking initialization. Study note: callers must handle the feature being compiled out cleanly.
