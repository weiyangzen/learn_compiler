# Research: sources/bpf-next/tools/testing/selftests/ipc/Makefile

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/ipc/Makefile`
- Purpose: build rule for the `ipc` selftest subset.
- Important symbols/config: normalizes `ARCH`, sets x86-specific `CFLAGS` for 32/64-bit, appends `$(KHDR_INCLUDES)`, builds `TEST_GEN_PROGS := msgque`.
- Dependencies: includes shared `../lib.mk`.
- Integration role: ensures `msgque.c` is compiled with the right UAPI header include path and architecture defines used by selftests.
- Risks: architecture rewrite logic is shell/sed based and only special-cases x86.
- Study notes: minimal Makefile; all behavior is delegated to `lib.mk`.
