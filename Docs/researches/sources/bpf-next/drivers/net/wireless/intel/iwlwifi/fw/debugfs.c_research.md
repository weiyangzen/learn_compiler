# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/debugfs.c

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/debugfs.c`
- Purpose: debugfs surface for manually triggering dumps, sending raw host commands, configuring host-event severities, inspecting firmware version/capability info, and driving periodic timestamp markers.
- Important symbols/configuration: macro-generated file-op wrappers (`FWRT_DEBUGFS_*`), writable handlers like `iwl_dbgfs_fw_dbg_collect_write()`, `iwl_dbgfs_send_hcmd_write()`, `iwl_dbgfs_enabled_severities_write()`, periodic marker workqueue `iwl_fw_timestamp_marker_wk()`, and seq-file implementation for `fw_info`.
- Dependencies/integration: calls directly into the debug core (`iwl_dbg_tlv_time_point()`, `iwl_fw_dbg_collect()`, `iwl_fw_send_timestamp_marker_cmd()`), transport send hooks (`fwrt->ops->send_hcmd`), and firmware metadata (`fw->ucode_capa.cmd_versions`, command-name lookup).
- Risks: `send_hcmd` accepts user-provided hex-encoded command payloads and relies on size/header consistency checks; debugfs read buffers are fixed-size stack/struct buffers, so outputs are intentionally bounded and could truncate future extensions; `fw_info` only dumps a few hard-coded capabilities plus all command-version entries.
- Study notes: `iwl_fwrt_dbgfs_register()` is the registration map; the seq-file path for `fw_info` is the easiest place to see how command-version metadata from firmware is surfaced to userspace.
