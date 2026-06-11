# Research: sources/bpf-next/tools/testing/selftests/mseal_system_mappings/Makefile

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mseal_system_mappings/Makefile`
- Purpose: build manifest for the `sysmap_is_sealed` selftest binary.
- Important symbols/config: `CFLAGS += -std=c99 -pthread -Wall $(KHDR_INCLUDES)` and `TEST_GEN_PROGS := sysmap_is_sealed`; includes `../lib.mk`.
- Dependencies/integration: registers one generated program with the selftests framework.
- Risks/study notes: only build metadata is visible here, so behavior of the actual test cannot be assessed from this work item.
