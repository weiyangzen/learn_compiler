# Research: sources/bpftrace/src/probe_types.cpp

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/probe_types.cpp`
Purpose: converts between textual probe names and `ProbeType` enums and provides stream formatting. Important symbols: `probetype`, `expand_probe_name`, `probetypeName`, and `operator<<`; matching is done against `PROBE_LIST` using lowercase comparison for `probetype()`. Dependencies: `PROBE_LIST` from the header and `util::to_lower`. Integration: shared normalization logic used by parsing, matching, and display code. Risks/study notes: `expand_probe_name()` lowercases the default result but searches aliases using the original input, so case behavior is not perfectly symmetric with `probetype()`.
