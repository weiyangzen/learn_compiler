# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_attach_override.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_attach_override.c`
Purpose: tests legacy single/override attach semantics across parent/child cgroups.

Important symbols/configuration: `prog_load()` returns trivial allow/drop cgroup skb programs. The test creates `/foo` and `/foo/bar/`, attaches drop with `BPF_F_ALLOW_OVERRIDE` to parent, confirms child inherits block until it attaches its own allow override, then exercises detach/re-attach combinations and invalid flag mixes.

Dependencies/integration: uses basic cgroup helpers and shell `ping`.

Risks: entirely behavior-driven by attach flag semantics; minimal introspection beyond ping success/failure. Path strings include a trailing slash for `BAR`, which the helpers must normalize consistently.

Study notes: this is the simpler precursor to the more advanced multi-attach tests.
