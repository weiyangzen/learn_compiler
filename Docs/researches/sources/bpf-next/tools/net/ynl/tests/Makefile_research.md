# Research: sources/bpf-next/tools/net/ynl/tests/Makefile

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/Makefile`
- Purpose: builds and installs YNL selftests, combining compiled C tests, shell wrappers, and helper files.
- Important config: `CFLAGS` includes YNL lib/generated headers and kselftest headers; sanitizer flags are enabled unless `NDEBUG=1`; binaries split across `TEST_GEN_PROGS` and `TEST_GEN_FILES`, shell/python assets in `TEST_PROGS` / `TEST_FILES`.
- Dependencies: `../Makefile.deps`, `../lib/ynl.a`, `../generated/protos.a`, kernel selftest helpers, and per-target extra flags like `CFLAGS_rt-link`.
- Integration role: test harness build glue; `run_tests` executes shell tests, `install` rewrites embedded paths and emits `kselftest-list.txt`.
- Risks/study notes: install-time `sed` rewrites rely on exact variable names in scripts; test execution assumes required kernel features/modules are available. Link targets use generated protocol stubs, so stale generation breaks tests here first.
