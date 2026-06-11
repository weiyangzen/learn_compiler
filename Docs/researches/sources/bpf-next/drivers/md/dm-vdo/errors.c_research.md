# Research: sources/bpf-next/drivers/md/dm-vdo/errors.c

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/errors.c`
Purpose: implements UDS/VDO error-to-string lookup, errno translation, and registration of additional internal error ranges. Important symbols: static `message_table`, `error_list`, `registered_errors`, `uds_string_error*()`, `uds_status_to_errno()`, `uds_register_error_block()`. Dependencies/integration: uses `errors.h` types/codes, logging, assertions, and buffer-formatting helpers; this is the bridge between UDS-specific status codes and kernel-facing `-errno`. Risks/study notes: `get_error_info()` treats reserved-but-undefined code ranges differently from known entries; `uds_status_to_errno()` collapses most unknown internal failures to `-EIO` and logs, so callers lose specificity unless they preserve original UDS status separately.
