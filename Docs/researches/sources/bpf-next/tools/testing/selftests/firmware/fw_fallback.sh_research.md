# Research: sources/bpf-next/tools/testing/selftests/firmware/fw_fallback.sh

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/firmware/fw_fallback.sh`
Purpose: tests firmware sysfs fallback loading and cancellation paths, including custom fallback triggers.

Important symbols/configuration: requires `TEST_REQS_FW_SYSFS_FALLBACK="yes"` and no custom path override; helpers `load_fw`, `load_fw_cancel`, `load_fw_custom*`, `load_fw_fallback_with_child`; `run_sysfs_main_tests()` covers timeout, wrong-content load, correct load, cancellation, and `SIGCHLD` interruption tolerance; `run_sysfs_custom_load_tests()` covers custom fallback path.

Dependencies: `fw_lib.sh`, sysfs nodes under `$DIR`, `/sys/class/firmware/timeout`.

Integration role: validates the userspace-helper fallback ABI and test_firmware module control files.

Risks: highly environment-dependent; distributions with udev rules that auto-cancel fallback requests are explicitly called out as incompatible unless adjusted. Busy-wait loops poll for `loading` files with coarse timeouts.

Study notes: the script distinguishes kernel standard fallback (`trigger_request`) from custom fallback (`trigger_custom_fallback`) and treats missing custom trigger as skip.
