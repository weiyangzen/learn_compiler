# Research: sources/bpf-next/tools/net/ynl/tests/rt-route.sh

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/rt-route.sh`
- Purpose: wrapper to set up netdevsim and run `rt-route`.
- Important symbols/config: shared nsim setup followed by binary execution.
- Dependencies: bash, shared helper.
- Integration role: ensures address configuration exists before route dump assertions.
- Risks/study notes: route expectations depend entirely on shared helper’s address setup.
