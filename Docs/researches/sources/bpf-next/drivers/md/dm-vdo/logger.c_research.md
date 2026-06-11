# Research: sources/bpf-next/drivers/md/dm-vdo/logger.c

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/logger.c`
- Purpose: kernel logging backend that adds VDO/UDS context such as interrupt state, device instance, and current thread name.
- Important symbols/config:
  - Global level: `vdo_log_level`, `vdo_get_log_level()`.
  - Formatting path: `emit_log_message_to_kernel`, `emit_log_message`, `vdo_log_embedded_message`.
  - Error helpers: `vdo_vlog_strerror`, `__vdo_log_strerror`.
  - Diagnostics: `vdo_log_backtrace`, `vdo_pause_for_logger`.
- Dependencies/integration:
  - Uses kernel `pr_*`/`printk`, scheduler context, and `vdo_get_thread_device_id()`.
  - Error-string rendering depends on `uds_string_error()`.
- Risks:
  - `vdo_get_log_level()` self-heals out-of-range values by rewriting the global; concurrent callers see best-effort behavior only.
  - Logging behavior varies by context; cross-thread log parsing must account for multiple prefixes.
- Study notes:
  - Kernel threads whose names already start with the module prefix are logged as thread-only to avoid redundant prefixes.
