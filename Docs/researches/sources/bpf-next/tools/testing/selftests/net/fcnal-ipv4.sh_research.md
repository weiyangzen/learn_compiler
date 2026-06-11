# Research: sources/bpf-next/tools/testing/selftests/net/fcnal-ipv4.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fcnal-ipv4.sh`
- Purpose: thin launcher for the IPv4 subset of the larger functional routing/VRF suite.
- Important symbols/configuration: simply runs `./fcnal-test.sh -t ipv4`.
- Dependencies/integration: exists so the big suite can be split into groupable test entry points.
- Risks/study notes: behavior is entirely delegated to `fcnal-test.sh`.
