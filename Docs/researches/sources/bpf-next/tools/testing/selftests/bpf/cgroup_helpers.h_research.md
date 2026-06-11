# Research: sources/bpf-next/tools/testing/selftests/bpf/cgroup_helpers.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/cgroup_helpers.h`
- Purpose: public header for the cgroup helper library, plus a `log_err` macro that prefixes file/line/errno.
- Important symbols: declarations for all cgroup v1/v2 helpers and `clean_errno()` / `log_err()`.
- Dependencies/integration: paired with `cgroup_helpers.c`.
- Risks/study notes: the API assumes Linux-specific cgroup and namespace semantics throughout.
