# Research: sources/bpf-next/drivers/media/platform/qcom/venus/dbgfs.c

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/dbgfs.c`
- Purpose: creates/removes a small debugfs surface for Venus runtime debugging and optional SSR fault injection.
- Important symbols: `venus_dbgfs_init()`, `venus_dbgfs_deinit()`, `fw_level` debugfs node bound to `venus_fw_debug`, and `fail_ssr` when `CONFIG_FAULT_INJECTION` is enabled.
- Dependencies/integration: plugs into driver probe/remove and exposes the global firmware debug level plus testing hooks used by ISR-thread fault injection logic.
- Risks/study notes: debugfs is optional and non-stable by design; the directory name is global (`venus`), so multiple-device behavior depends on debugfs semantics rather than per-device namespacing.
