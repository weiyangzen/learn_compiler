# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/pm_netlink.sh

Source group: `group-004648-ad178ea68de4`
Grouped report: `Docs/researches/groups/group-004648-ad178ea68de4_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/pm_netlink.sh`
- Purpose: black-box CLI test for the path-manager netlink control surface, exercised either through `pm_nl_ctl` or `ip mptcp`.
- Important symbols/config: single namespace `ns1`, shared stderr temp file `err`, backend-sensitive formatters `format_limits()` and `format_endpoints()`, and wrapper functions (`add_endpoint`, `set_limits`, `show_endpoints`, etc.) that all target the same namespace.
- Key mechanics: `check()` runs a command, compares stdout to an expected string via `mptcp_lib_check_output()`, and records TAP results; the test sequence covers default dumps, add/get/delete/flush semantics, duplicate addresses, hard limits, explicit IDs, wraparound allocation, and flag changes including `backup` and optionally `fullmesh`.
- Dependencies: `mptcp_lib.sh`, `ip`, optionally `./pm_nl_ctl`, and kernel support for MPTCP PM netlink.
- Integration role: focused regression suite for endpoint/limit CRUD semantics and output formatting, complementary to the larger data-transfer scenarios.
- Risks: very output-format sensitive; backend differences are normalized only for expected text, so any CLI output change can break tests without a kernel behavior change.
- Study notes: compare `format_endpoints()`/`format_limits()` with `mptcp_lib_pm_nl_format_endpoints()` to understand how the script hides backend differences; the `mptcp_lib_expect_all_features` path tightens default-limit assertions.
