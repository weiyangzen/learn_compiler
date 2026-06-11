# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_link.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_link.c`
Purpose: tests link-based cgroup attachment lifecycle, mixing with legacy attachments, link updates, query behavior, and auto-detach after cgroup teardown.

Important symbols/configuration: `ping_and_check()` uses BSS counters `calls` and `alt_calls` to observe effective program set. The main test attaches the same program by links across a four-level hierarchy, queries effective program counts/IDs, mixes legacy and link attachments, updates linked programs to `egress_alt`, uses compare-exchange `bpf_link_update`, closes cgroup FDs before detaching links, and validates `link_info`.

Dependencies/integration: depends on `test_cgroup_link.skel.h`, cgroup helpers, and shell `ping`.

Risks: lifecycle-heavy and stateful; failures may be due to attach semantics, link update permissions, or cleanup behavior. It explicitly tests that links survive cgroup FD closure but not cgroup destruction.

Study notes: this file complements `cgroup_attach_multi.c` by covering the same space through the newer link abstraction.
