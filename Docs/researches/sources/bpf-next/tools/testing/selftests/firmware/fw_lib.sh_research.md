# Research: sources/bpf-next/tools/testing/selftests/firmware/fw_lib.sh

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/firmware/fw_lib.sh`
Purpose: shared shell helper library for firmware selftests.

Important symbols/configuration: establishes `$DIR=/sys/devices/virtual/misc/test_firmware`; discovers kernel config/support bits via `/proc/config.gz` or heuristics; sets and restores firmware path/timeout/sysfs-fallback sysctls; creates temporary firmware payloads and random files; central cleanup via `test_finish()`.

Dependencies: root privileges, `modprobe`, optional `configs` module, optional `xz`/`zstd`, sysfs knobs under firmware class.

Integration role: common environment/bootstrap layer for all firmware scripts.

Risks: global state mutation is extensive: module autoloading, `/sys/module/firmware_class/parameters/path`, `/proc/sys/kernel/firmware_config/*`, timeout tuning. Scripts rely on `trap` cleanup to restore state.

Study notes: if `/proc/config.gz` is unavailable, feature detection falls back to heuristics, reducing certainty for some skip decisions.
