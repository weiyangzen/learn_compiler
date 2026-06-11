# Research: sources/bpf-next/tools/testing/selftests/verification/Makefile

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/verification/Makefile`
Purpose: kselftest Makefile for the `verificationtest-ktap` script-based test. Important config: `TEST_PROGS := verificationtest-ktap`, `TEST_FILES := test.d settings`, `EXTRA_CLEAN := $(OUTPUT)/logs/*`, `include ../lib.mk`. Integration role: registers the test program and supporting files with the selftest framework. Risks/study notes: no source-level implementation is visible here beyond harness wiring.
