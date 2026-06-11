# Research: sources/bpf-next/tools/testing/selftests/gpio/gpio-aggregator.sh

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-aggregator.sh`
- Purpose: end-to-end kselftest for `gpio-aggregator`, covering configfs/sysfs creation paths, reconfiguration rules, deferred probe behavior, module unload semantics, forwarding correctness, and a stress race around `new_device`/`delete_device` plus module reloads.
- Important symbols/config: `CONFIGFS_SIM_DIR`, `CONFIGFS_AGG_DIR`, `SYSFS_AGG_DIR`, helper families `sim_*` and `agg_*`, and external helpers `gpio-chip-info`, `gpio-line-name`, `gpio-mockup-cdev`. It bootstraps two `gpio-sim` chips with two 16-line banks each and validates both configfs state and live character-device-visible state.
- Integration/risk/study: tightly coupled to kernel configfs/sysfs layout and module behavior; many assertions intentionally verify that live/offline/deferred states differ. Shell risks are timing sensitivity (`sleep 0.1`, `sleep 1`), unquoted globs/vars in some places, and dependence on exact sysfs topology under `/sys/devices/platform/$DEV_NAME`.
