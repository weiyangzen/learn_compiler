# Research: sources/bpf-next/tools/testing/selftests/kselftest/runner.sh

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest/runner.sh`
- Purpose: shared shell runner for executing one or many selftests under the common KTAP harness, including per-test settings, timeout control, optional network namespaces, and prefixed logging.
- Important symbols: `tap_prefix()`, `tap_timeout()`, `run_one()`, `run_many()`, `run_in_netns()`, environment knobs like `kselftest_default_timeout`, `per_test_logging`, `RUN_IN_NETNS`.
- Dependencies/config: requires `BASE_DIR` to be set before sourcing; optionally uses `/usr/bin/perl`, `/usr/bin/timeout`, `/usr/bin/stdbuf`, `ip netns`, per-directory `settings` files, and `ktap_helpers.sh`.
- Integration role: central execution harness for selftest binaries/scripts after build/install.
- Risks: heavy use of `eval` for per-test argument variable lookup; command construction is shell-string based. Namespace execution spawns subshells and manually replays counter updates, which is easy to drift if new exit classes are added.
- Study notes: the runner treats executable scripts, non-executable shebang scripts, and `ksft_runner.sh` wrappers as separate cases.
