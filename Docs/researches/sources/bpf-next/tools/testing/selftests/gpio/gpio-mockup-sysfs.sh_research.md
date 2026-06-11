# Research: sources/bpf-next/tools/testing/selftests/gpio/gpio-mockup-sysfs.sh

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-mockup-sysfs.sh`
- Purpose: overrides line access helpers from `gpio-mockup.sh` so the same test logic can exercise deprecated GPIO sysfs ABI instead of cdev.
- Important symbols/config: discovers mounted sysfs, computes global GPIO numbers from platform `base` files, and implements `get_line`, `set_line`, `release_line` via `/sys/class/gpio/{export,unexport}` and `active_low/direction/value`.
- Integration/risk/study: plugs into `gpio-mockup.sh` by replacing helper functions only; core module-load test flow stays shared. It assumes legacy sysfs GPIO support is built and available, and its global `sysfs_nr/sysfs_ldir` state means only one active line is modeled at a time.
