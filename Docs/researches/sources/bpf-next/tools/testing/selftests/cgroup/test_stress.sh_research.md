# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_stress.sh

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_stress.sh`
- Purpose: convenience wrapper to run `test_core` under `with_stress.sh` with subsystem and fork stressors enabled.
- Important symbols: invokes `./with_stress.sh -s subsys -s fork ${OUTPUT:-.}/test_core`.
- Dependencies: companion script `with_stress.sh`, built `test_core`, and whatever stress infrastructure that wrapper expects.
- Integration role: exercises core cgroup tests under added system stress to expose races that may not trigger in the normal path.
- Risks: behavior depends almost entirely on the external wrapper script, which is not shown here.
- Study notes: this file is just an execution mode selector; the real stress logic lives outside the visible prompt.
