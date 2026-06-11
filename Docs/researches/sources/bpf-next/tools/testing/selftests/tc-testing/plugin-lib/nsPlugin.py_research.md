# Research: sources/bpf-next/tools/testing/selftests/tc-testing/plugin-lib/nsPlugin.py

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/plugin-lib/nsPlugin.py`
Purpose: plugin that provisions a network namespace and required devices for namespace-scoped tc tests. Important symbols/config: `prepare_test()`, `adjust_command()` prefixing `ip netns exec`, pyroute2-backed `_nl_ns_create/_destroy`, shell-batch fallback `_ipr2_ns_create/_destroy`, and persistent `_proc` running `$IP -b -`. Dependencies/integration: depends on `tdc_config`, optional `pyroute2`, `subprocess`, namespace/device names in `self.args.NAMES`, and the base `TdcPlugin`. Risks/study notes: resource lifecycle is critical here; it polls for namespace/device visibility, can leak state on abnormal exits, and uses a long-lived stdin-fed `ip` process for batched commands.
