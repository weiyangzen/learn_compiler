# Research: sources/bpf-next/include/linux/platform_data/hirschmann-hellcreek.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/hirschmann-hellcreek.h`
- Platform-data for the Hirschmann Hellcreek TSN switch.
- Important symbol: `struct hellcreek_platform_data` with switch name, port count, 100/1000 Mbps mode flag, TSN feature flags (`qbv_*`, `qbu_support`), and `module_id`.
- Integration role: conveys hardware SKU/feature configuration to the switch driver.
- Risks/study notes: several fields are plain `int` booleans rather than `bool`, so there is no type-level validation. TSN capability exposure is entirely platform-declared here.
