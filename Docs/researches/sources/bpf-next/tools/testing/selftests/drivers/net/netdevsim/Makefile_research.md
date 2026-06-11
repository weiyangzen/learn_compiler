# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/Makefile

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/Makefile`
- Purpose: manifest for netdevsim driver selftests.
- Important symbols/config: `TEST_PROGS` lists devlink, ethtool, FIB, nexthop, psample, tc visibility, UDP tunnel tests; `TEST_FILES` includes shared `ethtool-common.sh`.
- Integration role: tells kselftest which scripts to ship/run.
- Risks: no build logic beyond inclusion of `../../../lib.mk`.
- Study notes: useful index of feature areas exercised through netdevsim.
