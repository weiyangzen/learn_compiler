# Research: sources/bpf-next/tools/testing/selftests/kselftest_harness/harness-selftest.sh

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest_harness/harness-selftest.sh`
- Purpose: shell wrapper that runs the selftest binary and diffs its output against the expected transcript.
- Important behavior: `set -e`; executes `harness-selftest > harness-selftest.seen || true`; then `diff -u` against `harness-selftest.expected`.
- Dependencies/integration: relies on the built binary and golden file in the same directory; ignores binary exit status because failures are expected inside the transcript.
- Risks: correctness is tied to exact output stability, including log stream choice and formatting.
- Study notes: the `|| true` is intentional so behavioral verification is based on output, not process exit code.
