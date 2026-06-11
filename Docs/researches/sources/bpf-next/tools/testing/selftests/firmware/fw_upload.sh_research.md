# Research: sources/bpf-next/tools/testing/selftests/firmware/fw_upload.sh

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/firmware/fw_upload.sh`
Purpose: validates firmware upload ABI exposed by the test_firmware driver, including registration, data transfer, cancellation, injected device errors, oversize handling, and multi-device independence.

Important symbols/configuration: `progress_states`, `errors`, `error_abort`; helper flow is `upload_register` -> `loading/data` writes -> `status/error` polling -> `upload_read` verification -> `upload_unregister`; `random_firmware()` generates payloads from `/dev/urandom`.

Dependencies: `fw_lib.sh`, sysfs upload nodes, `dd`, `cmp`.

Integration role: tests the less common “device uploads firmware supplied by userspace” path, not request_firmware consumption.

Risks: timing/polling loops are tight but finite; driver-specific status strings are hardcoded. Temporary random payloads are stored in `/tmp`.

Study notes: error injection is encoded as textual control records written into the device’s `data` file, making the test interface itself part of the ABI under test.
