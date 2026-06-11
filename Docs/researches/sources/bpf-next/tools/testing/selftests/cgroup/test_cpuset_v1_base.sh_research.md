# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset_v1_base.sh

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset_v1_base.sh`
- Purpose: basic read/write smoke test for cpuset v1 control files.
- Important symbols: `ITF_MATRIX` lists interfaces, test values, and whether writes must happen at the root cpuset; `write_test()` performs write-back verification.
- Dependencies: root and an existing cpuset v1 mount.
- Integration role: legacy v1 coverage for plain interface mutability rather than semantics.
- Risks: assumes the tested values are valid on the host topology; no cleanup of modified root-only controls beyond overwriting during the sequence.
- Study notes: useful mainly as a compatibility smoke test when v1 is still deployed.
