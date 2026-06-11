# Research: sources/bpf-next/tools/testing/selftests/devices/error_logs/test_device_error_logs.py

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/devices/error_logs/test_device_error_logs.py`
Purpose: parse `/dev/kmsg`, extract structured records with `RE_log` / `RE_tag`, group logs by `DEVICE`, and fail one ksft test per device that emitted severity `<= PREFIX_ERROR` (`3`). Important symbols are global `logs`, `error_log_per_device`, `parse_kmsg()`, and `generate_per_device_error_log()`; on success it intentionally reports plan `0` and prints “No device error logs found”. Risk/study note: the final in-progress `current_log` is never appended at EOF unless another log header arrives, so the last kernel message can be missed.
