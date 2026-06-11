# Research: sources/bpf-next/tools/testing/selftests/net/rds/Makefile

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/rds/Makefile`
- Purpose and role: stages the RDS test suite and generates an `include.sh` file at build time that records the build directory.
- Important symbols and dependencies: `all` target emitting `mk_build_dir=...`, `TEST_PROGS := run.sh`, `TEST_FILES` (`include.sh`, `settings`, `test.py`), `EXTRA_CLEAN`, and `../../lib.mk`.
- Risks and study notes: unusual compared with simpler selftest makefiles because runtime needs to rediscover the original kernel build tree.
