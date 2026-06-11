# Research: sources/bpf-next/tools/testing/selftests/landlock/Makefile

Source group: `group-004630-6552db5f0b15`
Grouped report: `Docs/researches/groups/group-004630-6552db5f0b15_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/Makefile`
- Purpose: build manifest for Landlock selftests and related helper binaries.
- Important symbols/config: `src_test := $(wildcard *_test.c)` auto-discovers test sources; `TEST_GEN_PROGS` builds one binary per `*_test.c` plus `fs_bench`; `TEST_GEN_PROGS_EXTENDED` lists static helper programs (`true`, `sandbox-and-launch`, `wait-pipe`, `wait-pipe-sandbox`).
- Dependencies/integration: includes `../lib.mk`, so it plugs into the kselftest build system. `KHDR_INCLUDES` implies dependency on installed kernel headers.
- Link/build behavior: regular tests get `-lcap -lpthread`; extended helpers get `-static`. The duplicated assignments appear once for short targets and once for `$(OUTPUT)/`-prefixed targets, matching kselftest conventions.
- Risks: wildcard source discovery means filename changes alter the build automatically; static linking for extended programs may fail on environments missing static libs.
- Study notes: `fs_bench` is treated as a generated program, not a test harness case, so benchmark and test binaries share the same build pipeline.
