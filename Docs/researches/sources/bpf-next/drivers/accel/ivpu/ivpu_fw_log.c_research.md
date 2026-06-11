# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_fw_log.c

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_fw_log.c`
- Purpose: parse firmware tracing buffers stored in BOs and render unread/all messages.
- Important symbols: module param `ivpu_fw_log_level`, `fw_log_from_bo()`, `fw_log_print_buffer()`, `ivpu_fw_log_print()`, `ivpu_fw_log_mark_read()`, `ivpu_fw_log_reset()`.
- Dependencies/integration: depends on tracing-buffer layout from `vpu_boot_api.h`, BO CPU mappings, and DRM printers; used by coredump, debugfs, and fallback error reporting.
- Risks/study notes: buffer parsing is defensive around canary/header/size but still trusts in-memory firmware-written structures after basic checks. Output sanitizes to printable/control characters and manages wraparound with `read_index`/`wrap_count`.
