# Research: sources/bpf-next/tools/testing/selftests/tc-testing/plugin-lib/scapyPlugin.py

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/plugin-lib/scapyPlugin.py`
Purpose: post-execution packet injector for tests with a `scapy` block. Important symbols/config: `post_execute()` normalizes single vs list scapy definitions, validates required keys, evaluates the packet expression, substitutes `$` variables in interfaces, and calls `sendp()` `count` times. Dependencies/integration: requires Scapy at import time, uses `Template`, `tdc_config.NAMES`, and test-case metadata populated by the runner. Risks/study notes: `eval()` on JSON-provided packet expressions is intentionally powerful but unsafe; failures to include required keys only print diagnostics.
