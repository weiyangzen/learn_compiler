# Research: sources/bpf-next/tools/testing/selftests/media_tests/Makefile

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/media_tests/Makefile`
Purpose: build rules for manual media controller/V4L2 stress tools.

Important symbols/configuration: `CFLAGS += -I../ $(KHDR_INCLUDES)`; `TEST_GEN_PROGS := media_device_test media_device_open video_device_test`.

Dependencies: `../lib.mk`, kernel media headers.

Integration role: compiles standalone binaries, but comments in source indicate they are not intended for automatic kselftest runs.

Risks: no shell wrappers or hardware detection; binaries may build cleanly but be unusable without real devices/root.

Study notes: this subtree is more like operator-driven diagnostic utilities than CI-grade selftests.
