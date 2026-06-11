# Research: sources/bpf-next/tools/power/cpupower/utils/helpers/bitmask.h

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/helpers/bitmask.h`
Public header for the local bitmask helper. It defines `struct bitmask` and the parsing/display/manipulation APIs used throughout the utilities. Integration role is to abstract CPU set handling away from individual commands. Study note: this is intentionally a bundled subset of libbitmask rather than a direct external dependency.
