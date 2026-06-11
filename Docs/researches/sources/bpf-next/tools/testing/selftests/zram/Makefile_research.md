# Research: sources/bpf-next/tools/testing/selftests/zram/Makefile

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/zram/Makefile`
Purpose: kselftest build manifest for zram shell tests. Important symbols/config: `TEST_PROGS := zram.sh`, `TEST_FILES := zram01.sh zram02.sh zram_lib.sh`, `EXTRA_CLEAN := err.log`, `include ../lib.mk`. Dependencies/integration: delegates execution to shell scripts rather than building binaries. Risks/study notes: test discovery depends on kselftest `lib.mk` conventions.
