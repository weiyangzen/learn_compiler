# Research: sources/bpf-next/tools/testing/selftests/power_supply/test_power_supply_properties.sh

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/power_supply/test_power_supply_properties.sh`
Purpose: enumerate one or more devices under `/sys/class/power_supply` and validate a fixed matrix of sysfs/uevent properties. Important configuration is `NUM_TESTS=33`, the optional single-device CLI override, and the per-property checks for ranges, enums, and units. Integration relies on `helpers.sh` plus KTAP output; the main maintenance risk is that plan counting must stay synchronized with the actual test list, and hardware diversity means many checks are intentionally optional rather than strict ABI guarantees.
