# Research: sources/bpf-next/tools/testing/selftests/ia64/Makefile

Source group: `group-004620-5efbfa558eab`
Grouped report: `Docs/researches/groups/group-004620-5efbfa558eab_research.md`

## `sources/bpf-next/tools/testing/selftests/ia64/Makefile`
- Purpose: minimal kselftest makefile for the IA-64 aliasing test.
- Important symbols/config: `TEST_PROGS := aliasing-test`, `all` target forwarding to that list, and inclusion of `../lib.mk` for standard selftest build/install rules.
- Integration role: declares `aliasing-test` as a runnable selftest program within the shared kselftest infrastructure.
- Risks: custom `clean` only removes the binary and bypasses any extra artifacts `lib.mk` might manage, though the file is otherwise straightforward.
- Study notes: this file is purely build wiring; the behavior lives in `aliasing-test.c`.
