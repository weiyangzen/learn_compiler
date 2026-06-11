# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dhc-utils.h

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dhc-utils.h`
- Purpose: inline helpers to decode DHC command responses across notification-version differences.
- Important symbols/configuration: `iwl_dhc_resp_status()` and `iwl_dhc_resp_data()` switch between `struct iwl_dhc_cmd_resp` and `_v1` based on `iwl_fw_lookup_notif_ver(... DEBUG_HOST_COMMAND ...)`.
- Dependencies/integration: depends on firmware command-version tables (`img.c` lookup helpers), RX packet length helper, and DHC ABI structs from `api/dhc.h`.
- Risks: callers must pass a non-NULL packet and honor the returned `ERR_PTR(-EINVAL)` / `(u32)-1` error conventions; versioning is keyed off notification version, so bad command-version tables would decode the wrong wire layout.
- Study notes: this is a good example of the repo’s standard ABI-compatibility pattern: version check first, then strict payload-length validation.
