# Research: sources/bpf-next/tools/net/ynl/tests/rt-addr.sh

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/rt-addr.sh`
- Purpose: wrapper that prepares nsim state and runs `rt-addr`.
- Important symbols/config: sources shared nsim helper and invokes binary.
- Dependencies: bash, shared helper.
- Integration role: environment bootstrap for the C address dump test.
- Risks/study notes: same shared netdevsim assumptions as other wrappers.
