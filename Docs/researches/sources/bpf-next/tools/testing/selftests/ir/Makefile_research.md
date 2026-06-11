# Research: sources/bpf-next/tools/testing/selftests/ir/Makefile

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/ir/Makefile`
- Purpose: build/run rules for IR loopback selftests.
- Important symbols/config: `TEST_PROGS := ir_loopback.sh`, `TEST_GEN_PROGS_EXTENDED := ir_loopback`, `APIDIR := ../../../include/uapi`, `CFLAGS += -Wall -O2 -I$(APIDIR)`.
- Dependencies: shared `../lib.mk`.
- Integration role: builds the C loopback binary and installs the shell wrapper as the runnable selftest entrypoint.
- Risks: depends on UAPI headers being available at the expected relative path.
- Study notes: separation between wrapper script and compiled test is intentional because module setup happens in shell.
