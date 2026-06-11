# Research: sources/bpf-next/tools/net/ynl/tests/test_ynl_cli.sh

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/test_ynl_cli.sh`
- Purpose: shell-level KTAP test of the Python YNL CLI across several families inside a temporary netns with netdevsim/veth devices.
- Important symbols/config: `ktap_*` helpers, `$ynl` defaulting to `../pyynl/cli.py`, per-family helpers like `cli_netdev_ops()`, `cli_rt_route_ops()`, and JSON request strings passed to `--do` / `--dump`.
- Dependencies: kselftest KTAP helpers, `ip`, `modprobe`, `netdevsim`, bash, CLI family availability from `--list-families`.
- Integration role: broad smoke test for CLI family discovery, request submission, object creation/deletion, and JSON output parsing.
- Risks/study notes: validation is grep-based and shallow; failures can stem from environment, missing family support, or output-format changes. Cleanup is best-effort and some add operations intentionally ignore cleanup errors.
