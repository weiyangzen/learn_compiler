# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cgroup_skb.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cgroup_skb.c`
- Purpose: validates readable/writable `__sk_buff` fields and packet access behavior for `cgroup/skb`.
- Important symbols/config: four positive direct context access tests cover packet pointers, metadata, `cb[]`, IP/port fields; negatives cover forbidden fields (`tc_classid`, `data_meta`, `flow_keys`), forbidden write to `napi_id`, and `tstamp` read/write asymmetry.
- Dependencies/integration: uses many `offsetof(struct __sk_buff, ...)` constants; split expectations for privileged vs unprivileged loads appear in some tests.
- Risks/study notes: useful as an allowlist/denylist snapshot for `cgroup/skb` ctx surface. The `tstamp` cases show that read/write permissions are field-specific, not just offset-specific.
