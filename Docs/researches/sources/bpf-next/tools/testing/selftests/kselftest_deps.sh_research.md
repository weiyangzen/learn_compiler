# Research: sources/bpf-next/tools/testing/selftests/kselftest_deps.sh

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest_deps.sh`
- Purpose: dependency checker that scans selftest Makefiles for `LDLIBS` usage, attempts trivial compile links against each referenced library, and reports pass/fail plus suggested target filtering.
- Important symbols: layered scanners `l1_test()`..`l5_test()`, `check_libs()`, `print_results()`, `targets` extraction from top-level `Makefile`.
- Dependencies/config: intended to run from `tools/testing/selftests`, requires a compiler argument, `grep`, `awk`, `sed`, `sort`, and writable temp files.
- Integration role: build-environment audit tool rather than a runtime selftest.
- Risks: Makefile parsing is heuristic and regex-based, so complex variable expansions can be missed or misclassified. It compiles an empty C file with each library independently, which may not capture ordering or multi-lib dependencies.
- Study notes: the five “levels” correspond to increasingly indirect library declaration styles, including `pkg-config` fallbacks and `IOURING_EXTRA_LIBS`.
