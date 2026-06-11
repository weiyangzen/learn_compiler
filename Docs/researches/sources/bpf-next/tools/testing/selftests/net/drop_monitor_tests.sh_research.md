# Research: sources/bpf-next/tools/testing/selftests/net/drop_monitor_tests.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/drop_monitor_tests.sh`
- Purpose: validates software and hardware drop-monitor capture paths.
- Important symbols/configuration: `setup()` loads `netdevsim`, creates a dummy device in a namespace, creates a `netdevsim` instance, and brings its netdev up; `sw_drops_test()` installs a dropping `tc flower` rule and uses `mausezahn` plus `dwdump`; `hw_drops_test()` flips a `devlink` trap between `trap` and `drop`.
- Dependencies/integration: requires root and many external tools (`ip`, `devlink`, `tshark`, `dwdump`, `udevadm`, `timeout`, `mausezahn`), plus a recent enough `tshark` dissector for `net_dm`.
- Risks/study notes: very environment-heavy and sensitive to tool/kernel availability; packet assertions are based on offline pcap inspection, not direct API calls.
