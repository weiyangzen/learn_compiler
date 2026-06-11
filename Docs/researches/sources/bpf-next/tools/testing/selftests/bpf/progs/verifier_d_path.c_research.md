# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_d_path.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_d_path.c`
- Purpose: ensures `bpf_d_path` helper is allowed only in appropriate tracing contexts.
- Important symbols/config: `d_path_accept` on `fentry/dentry_open` succeeds; identical logic on `fentry/d_path` fails with “helper call is not allowed in probe.”
- Dependencies/integration: uses helper `bpf_d_path` and a simple stack buffer.
- Risks/study notes: same instruction sequence, different attach point, different outcome. Good minimal fixture for helper availability gating by program/attach type.
