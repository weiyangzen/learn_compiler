# Research: sources/bpf-next/tools/testing/selftests/tc-testing/plugin-lib/rootPlugin.py

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/plugin-lib/rootPlugin.py`
Purpose: simple plugin enforcing root execution for the tc suite. Important symbols/config: `pre_suite()` checks `os.geteuid()` and exits on non-root. Dependencies/integration: base-class plugin hook plus `tdc_config` import. Risks/study notes: hard exit in plugin setup means callers must arrange privilege before any suite work begins.
