# Research: sources/bpf-next/tools/testing/selftests/mm/ksft_cow.sh

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/ksft_cow.sh`
- Purpose: wrapper for `./run_vmtests.sh -t cow`.
- Important symbols/config: no local logic beyond `set -e`.
- Dependencies: `run_vmtests.sh`.
- Integration role: groups copy-on-write MM tests.
- Risks: delegated entirely to runner.
- Study notes: category-only entrypoint.
