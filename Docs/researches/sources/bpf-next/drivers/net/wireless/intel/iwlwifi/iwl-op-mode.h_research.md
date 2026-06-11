# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-op-mode.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-op-mode.h`
- Purpose: defines the operational-mode abstraction between transport and firmware/mac80211-facing logic, including lifecycle callbacks and firmware error reporting interface.
- Important symbols: `enum iwl_fw_error_type`, `enum iwl_fw_error_context`, `struct iwl_fw_error_dump_mode`, `struct iwl_op_mode_ops`, `struct iwl_op_mode`, and inline dispatch helpers (`iwl_op_mode_*`).
- Dependencies: Linux networking/debugfs/NAPI types, debug TLV types, and transport uses this header for callback invocation.
- Integration role: formal boundary between transport and concrete opmodes; transport can start/stop, deliver RX, queue notifications, and report fatal errors without knowing opmode internals.
- Risks/study notes: callback sleeping rules vary per hook and are documented inline; `dump_error` callers must respect the `context` handshake, especially around resets/stops.
