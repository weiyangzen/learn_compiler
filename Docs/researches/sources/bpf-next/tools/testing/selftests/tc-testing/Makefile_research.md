# Research: sources/bpf-next/tools/testing/selftests/tc-testing/Makefile

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/Makefile`
Purpose: build/install manifest for the `tc-testing` selftest suite. Important symbols/config: `TEST_PROGS += tdc.sh` and `TEST_FILES := action-ebpf tdc*.py Tdc*.py plugins plugin-lib tc-tests scripts`. Dependencies/integration: packages the shell launcher, Python framework, eBPF object, plugins, and JSON test catalogs through `../lib.mk`. Risks/study notes: all referenced artifacts are runtime inputs for the test controller rather than compile-time products here.
