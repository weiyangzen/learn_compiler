# Research: sources/bpf-next/sound/soc/intel/avs/debug.h

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/debug.h`
Purpose: shared debug/logging declarations and small helpers. Important symbols are the log-buffer address/size macros, `avs_log_buffer_status_locked()`, APL log layout definitions, and `AVS_SET_ENABLE_LOGS_OP(name)` which conditionally populates platform DSP ops. Integration role: abstracts per-platform firmware log buffer access and hides `CONFIG_DEBUG_FS` stubs from the rest of the driver. Risks/study notes: `avs_log_buffer_addr()` depends on platform-specific `log_buffer_offset` returning a non-negative offset; callers must treat `NULL` as “no log window”.
