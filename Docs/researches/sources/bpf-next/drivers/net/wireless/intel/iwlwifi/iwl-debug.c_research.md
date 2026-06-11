# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-debug.c

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-debug.c`
- Implements the concrete logging backends declared in `iwl-debug.h`: warn/info/crit wrappers via `__iwl_fn`, `__iwl_err()` with mode-sensitive printing and tracing, and `__iwl_dbg()` for debug-level/ratelimited printk plus tracing.
- Integration role is dual-path observability: kernel log emission and `trace_iwlwifi_*` tracepoint emission. Risks/study points: `IWL_ERR_MODE_TRACE_ONLY` skips device logging but still traces; debug printk output is compiled out unless `CONFIG_IWLWIFI_DEBUG`, while tracing can remain active under device tracing.
