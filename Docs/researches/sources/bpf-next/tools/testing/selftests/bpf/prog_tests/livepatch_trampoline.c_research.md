# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/livepatch_trampoline.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/livepatch_trampoline.c`
- Purpose: verifies tracing trampolines against livepatched functions, including both attach-order cases (`fentry` first vs `fexit` first).
- Important symbols/config: `LIVEPATCH_ENABLED_PATH`; `load_livepatch()` loads `samples/livepatch/livepatch-sample.ko` from `KBUILD_OUTPUT` or a relative tree; `read_proc_cmdline()` reads `/proc/cmdline` to hit the patched path; `__test_livepatch_trampoline()` asserts `fentry_hit`/`fexit_hit`.
- Dependencies/integration: relies on `testing_helpers.h` module helpers, `/sys/kernel/livepatch`, system module state, and `livepatch_trampoline.skel.h`.
- Risks/study notes: environment-heavy and stateful; explicit retry/unload logic handles leftover modules from prior runs. Good reference for tests that must coordinate kernel config, modules, and tracing attach order.
