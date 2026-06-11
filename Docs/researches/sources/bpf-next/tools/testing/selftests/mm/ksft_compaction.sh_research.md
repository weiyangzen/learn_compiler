# Research: sources/bpf-next/tools/testing/selftests/mm/ksft_compaction.sh

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/ksft_compaction.sh`
- Purpose: thin wrapper invoking `./run_vmtests.sh -t compaction`.
- Important symbols/config: `set -e` and single delegated test selector.
- Dependencies: external `run_vmtests.sh`.
- Integration role: kselftest category launcher.
- Risks: none in-script beyond delegated runner behavior.
- Study notes: same pattern repeats across the `ksft_*.sh` wrappers.
