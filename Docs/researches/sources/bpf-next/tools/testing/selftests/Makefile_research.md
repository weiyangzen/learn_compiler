# Research: sources/bpf-next/tools/testing/selftests/Makefile

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/Makefile`
Purpose: top-level orchestrator for Linux kselftests. Important configuration includes the alphabetized `TARGETS` list, `SKIP_TARGETS` defaults, `FORCE_TARGETS`, out-of-tree build handling (`O`, `KBUILD_OUTPUT`, `BUILD`, `KHDR_INCLUDES`), and aggregate targets like `all`, `run_tests`, `install`, and `gen_tar`. Integration role: this is the build/install/run entry point that fans out into each subsystem directory and emits the consolidated test list. Study note: much of the logic exists to make disparate sub-Makefiles work uniformly both in-tree and out-of-tree.
