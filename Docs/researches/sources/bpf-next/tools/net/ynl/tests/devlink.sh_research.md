# Research: sources/bpf-next/tools/net/ynl/tests/devlink.sh

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/devlink.sh`
- Purpose: wrapper to prepare netdevsim state and run the compiled `devlink` test binary.
- Important symbols/config: sources `ynl_nsim_lib.sh`, calls `nsim_setup`, then executes sibling `devlink`.
- Dependencies: bash, `realpath`, shared nsim helper.
- Integration role: ensures device/environment preconditions for the C test.
- Risks/study notes: inherits all netdevsim setup assumptions from `ynl_nsim_lib.sh`; no extra cleanup logic here.
