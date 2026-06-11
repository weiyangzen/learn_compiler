# Research: sources/bpf-next/tools/testing/selftests/rtc/Makefile

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rtc/Makefile`
- Purpose: build definition for the RTC selftest target `rtctest`.
- Important config: `CFLAGS += -O3 -Wl,-no-as-needed -Wall -I$(top_srcdir)/usr/include`, `LDLIBS += -lrt -lpthread -lm`, `TEST_GEN_PROGS = rtctest`, `TEST_FILES := settings`.
- Dependencies/integration: includes `../lib.mk`, so it fits the kselftest build harness conventions.
- Risks: `-Wl,-no-as-needed` in `CFLAGS` is linker-specific and relies on the surrounding build system passing flags through compatibly.
- Study notes: unrelated to rseq logic, but it shows the broader selftests tree uses small per-directory make fragments plus shared infrastructure.
