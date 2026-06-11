# Research: sources/bpf-next/tools/testing/selftests/kcmp/Makefile

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kcmp/Makefile`
- Purpose: build rule for the `kcmp` selftest.
- Important symbols/config: `CFLAGS += $(KHDR_INCLUDES)`, `TEST_GEN_PROGS := kcmp_test`, `EXTRA_CLEAN := $(OUTPUT)/kcmp-test-file`.
- Dependencies: includes `../lib.mk`.
- Integration role: compiles the single binary and cleans up the temporary file used by the test.
- Risks: cleanup path uses hyphenated filename matching the runtime test artifact.
- Study notes: simple one-binary selftest packaging.
