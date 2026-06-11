# Research: sources/bpf-next/tools/testing/selftests/module/Makefile

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/module/Makefile`
- Purpose: kselftest build manifest for the `module` subset.
- Important symbols/config: `TEST_PROGS := find_symbol.sh`; empty `all` target prevents bare `make` from running tests; includes `../lib.mk` for standard selftest wiring.
- Dependencies/integration: integrates the shell test into the generic selftests framework.
- Risks/study notes: no compiled artifacts or clean logic here; behavior is almost entirely delegated to `lib.mk` and the script.
