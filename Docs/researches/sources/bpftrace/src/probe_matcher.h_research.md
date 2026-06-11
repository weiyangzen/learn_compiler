# Research: sources/bpftrace/src/probe_matcher.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/probe_matcher.h`
Purpose: defines the probe-list metadata tables and the `ProbeMatcher` interface for wildcard expansion and listing. Important symbols/configuration: `ProbeListItem`, `SW_PROBE_LIST`, `HW_PROBE_LIST`, `TIME_UNITS`, `SIGNALS`, public match/list APIs, and virtual symbol-source helpers for testability/override. Dependencies: Linux perf event constants, AST attach points, BTF, and kernel/user symbol provider types. Integration: centralizes user-visible probe taxonomy and the service surface used by listing/matching code. Risks/study notes: the static probe tables are ABI/user-interface data as much as code; wrong aliases, perf IDs, or default periods would affect CLI semantics directly.
