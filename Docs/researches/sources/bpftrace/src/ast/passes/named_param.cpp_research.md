# Research: sources/bpftrace/src/ast/passes/named_param.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/named_param.cpp`
- Purpose: rewrites `getopt(...)` calls into map accesses and collects default-value/type metadata for named parameters.
- Important symbols: `NamedParamPass`, `used_args`, `defaults`, `CreateNamedParamsPass()`.
- Dependencies/integration: depends on `BPFtrace` config (`max_strlen`) for string type sizing and returns `NamedParamInfo` state later consumed by resource analysis/global var setup.
- Risks/study notes: only literal defaults are accepted (`bool`, string, integer, negative integer); repeated uses of the same option must keep identical default and description; transformed expression becomes `@name[0]`, so this pass assumes map-based runtime storage.
