# Research: sources/bpf-next/tools/testing/selftests/mount/run_unprivileged_remount.sh

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mount/run_unprivileged_remount.sh`
- Purpose: wrapper that runs `./unprivileged-remount-test` only when user namespace mapping support is present.
- Important symbols/config: `ksft_skip=4`; checks for `/proc/self/uid_map` and emits a warning/skip otherwise.
- Dependencies/integration: fronts the compiled remount test for kselftest.
- Risks/study notes: this is a capability probe only; deeper failures are left to the C test.
