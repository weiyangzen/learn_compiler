# Research: sources/bpf-next/tools/testing/selftests/bpf/test_progs.c

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_progs.c`
- Purpose: main generic selftests runner for BPF program-oriented tests, with filtering, subtests, logging capture, JSON reporting, worker processes, watchdog timeouts, network namespace setup, and cgroup setup.
- Important symbols/config:
  - Global `env` (`struct test_env`) is the central runtime state.
  - `stdio_hijack*()` captures stdout/stderr into per-test or per-subtest memstreams unless running verbose in the main process.
  - Watchdog pipeline: `watchdog_init()`, `watchdog_start()`, `watchdog_timer_func()`, `watchdog_stop()`.
  - Test selection/filtering: `glob_match`, `should_run`, `should_run_subtest`, `parse_arg`.
  - Parallel mode: `server_main()` manages worker processes over `SOCK_SEQPACKET`; `dispatch_thread()` sends `MSG_DO_TEST` and reconstructs logs/subtests.
  - Test registry is generated from `<prog_tests/tests.h>` into `prog_test_defs[]`.
- Dependencies:
  - Local framework headers: `test_progs.h`, `testing_helpers.h`, `cgroup_helpers.h`, `network_helpers.h`, `json_writer.h`.
  - libbpf/BTF APIs and kernel keyring syscall (`add_key`) via `register_session_key()`.
  - External test module `bpf_testmod.ko` via helper functions.
- Integration role: this is the harness that turns many independent test sources into a selectable, parallelizable test suite with consistent logging and pass/fail accounting.
- Risks:
  - Global mutable state plus worker IPC makes correctness sensitive to ordering and cleanup.
  - The stdout redirection model is glibc-specific; non-glibc builds fall back to weaker behavior.
  - Failures in namespace/cgroup reset paths call `exit(EXIT_ERR_SETUP_INFRA)`, so harness infrastructure issues abort the whole run.
  - Worker/server message protocol is hand-rolled and size-fixed; mismatches would fail hard.
- Study notes:
  - `run_one_test()` is the core execution lifecycle for a single test.
  - `dump_test_log()` and JSON emission show how results are materialized for both humans and tooling.
  - `main()` is worth reading end-to-end because it wires argument parsing, feature setup, worker launch, and final summary.
