# Research: sources/bpf-next/tools/testing/selftests/power_supply/helpers.sh

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/power_supply/helpers.sh`
Purpose: provide reusable KTAP-oriented shell helpers for validating power-supply sysfs properties and `uevent` contents. Important functions are `test_sysfs_prop*`, `_check_sysfs_prop_available`, `to_human_readable_unit`, `dump_file`, and `__test_uevent_prop`; dependencies are the KTAP helper functions sourced from `ktap_helpers.sh` and the global `DEVNAME`. Risks/study notes: numeric validation is shell/`awk` based, values are read directly from sysfs without trimming, and optional-property helpers intentionally convert missing files into skips rather than failures.
