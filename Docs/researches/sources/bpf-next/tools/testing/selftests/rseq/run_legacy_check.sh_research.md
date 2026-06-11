# Research: sources/bpf-next/tools/testing/selftests/rseq/run_legacy_check.sh

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/run_legacy_check.sh`
- Purpose: shell wrapper to run `legacy_check` with glibc’s automatic rseq registration disabled.
- Important config: sets `GLIBC_TUNABLES="${GLIBC_TUNABLES:-}:glibc.pthread.rseq=0"`.
- Dependencies/integration: relies on a `legacy_check` binary elsewhere in the selftests build; complements `rseq.c`’s libc/no-libc ownership logic.
- Risks: assumes glibc tunables are honored and shell environment concatenation is acceptable.
- Study notes: the wrapper highlights that many tests need to force “library-managed” rather than “glibc-managed” registration paths.
