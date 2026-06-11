# Research: sources/bpf-next/tools/testing/selftests/net/rtnetlink.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/rtnetlink.sh`
- Purpose: large bash selftest suite that drives many `ip`/`tc`/`bridge` rtnetlink paths for coverage, using a shared dummy device and optional per-test netns setup.
- Important symbols/configuration: `ALL_TESTS` defines manifest-like execution order; `run_cmd*` wrappers centralize command execution and failure accounting via global `ret`; helpers like `kci_add_dummy`, `kci_test_netconf`, `end_test`, `check_err`, `check_fail` implement a lightweight harness; many tests gate on tool support with `run_cmd_grep` or module presence.
- Dependencies/integration: sources `lib.sh`, requires root, `ip`, `tc`, `jq`, and often kernel modules/features such as `fou`, `netdevsim`, `macsec`, `vrf`, `bond`, `team`; used as an umbrella regression script for rtnetlink-related call paths.
- Risks/study notes: heavily stateful and side-effectful (`sysctl`, `modprobe`, `debugfs`, netns creation, background jobs); some commands intentionally bypass wrappers, so failures may be less visible; cleanup is uneven in a few paths and relies on successful sequencing, making this script sensitive to environment drift and partial test failures.
