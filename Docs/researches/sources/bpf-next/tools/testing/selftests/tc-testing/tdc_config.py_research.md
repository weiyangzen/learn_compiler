# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tdc_config.py

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tdc_config.py`
Purpose: central configuration for command templating and environment passed to subprocesses. Important symbols are `NAMES` entries like `TC`, `IP`, `DEV0/1/2`, `DUMMY`, `ETH`, `TIMEOUT`, `NS`, and `EBPFDIR`, plus optional override loading from `tdc_config_local.py` and `EXTRA_NAMES`. Integration role: shared config consumed by `tdc.py` for template substitution and runtime defaults. Risks/study notes: hard-coded binary paths (`/sbin/tc`, `/sbin/ip`, `/usr/sbin/ethtool`) make the suite sensitive to distro layout unless overridden locally.
