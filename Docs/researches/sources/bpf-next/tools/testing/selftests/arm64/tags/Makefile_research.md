# Research: sources/bpf-next/tools/testing/selftests/arm64/tags/Makefile

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/tags/Makefile`
- Purpose/role: minimal build file for the tagged-address syscall selftest.
- Key symbols/deps/risks: adds `$(KHDR_INCLUDES)`, builds `tags_test`, then includes `../../lib.mk`. Integration role is simple, but kernel-header include wiring matters because the test uses prctl and utsname ABI.
