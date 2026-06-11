# Research: sources/bpf-next/tools/testing/selftests/firmware/fw_run_tests.sh

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/firmware/fw_run_tests.sh`
Purpose: top-level firmware test orchestrator across emulated kernel configuration modes.

Important symbols/configuration: runs `fw_namespace` first, then calls `fw_filesystem.sh`, `fw_fallback.sh`, and `fw_upload.sh` under combinations of `force_sysfs_fallback` / `ignore_sysfs_fallback` to emulate rare/distro/android firmware-loader configs.

Dependencies: `fw_lib.sh` for module/setup/sysctl helpers, the three scripts, and `fw_namespace`.

Integration role: aggregates the whole firmware selftest suite into one entry point.

Risks: depends on writable kernel fallback control knobs; otherwise it falls back to “current config only” mode. Side effects stack across script invocations.

Study notes: the config labels are documentation in themselves for expected firmware-loader deployment profiles.
