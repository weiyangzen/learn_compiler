# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rfi.c

Source group: `group-002817-c7f42fad7e6a`
Grouped report: `Docs/researches/groups/group-002817-c7f42fad7e6a_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rfi.c`

Purpose: defines a default RFI mitigation lookup table, provides commands to push/query RFI frequency configuration, and logs firmware RFI deactivation notifications.

Important symbols/configuration:
- `iwl_rfi_table[]` is a static LUT mapping DDR frequencies (scaled in 16.666 MHz units) to channel/band exclusion entries.
- `iwl_rfi_supported()` currently hard-disables the feature by always returning `false`, with a comment saying platform bugfix detection is not implemented yet.
- `iwl_rfi_send_config_cmd()` fills `iwl_rfi_config_cmd` from the default table or caller-provided table, sets `oem=1` for custom tables, and sends `RFI_CONFIG_CMD`.
- `iwl_rfi_get_freq_table()` sends `RFI_GET_FREQ_TABLE_CMD`, validates exact payload size, and returns a duplicated response buffer.
- `iwl_rfi_deactivate_notif_handler()` logs the FW-provided deactivation reason.

Dependencies:
- Uses system-group firmware commands and `struct iwl_rfi_*` APIs from firmware headers.
- Locks with `mvm->mutex` around config send.

Integration role:
- Minimal subsystem wrapper for a currently disabled feature; hooks exist in `mvm.h` and RX handler registration in `ops.c`.
- Default table encodes platform/board-specific interference knowledge for future enablement.

Risks:
- Since `iwl_rfi_supported()` is hardcoded false, command/query functions return `-EOPNOTSUPP` unless that gate changes.
- The default LUT is data-heavy and easy to misedit; correctness depends on exact channel/band encoding.

Study notes:
- Treat this as dormant infrastructure: the interesting part is the table format and command plumbing, not active runtime behavior.
- If enablement work happens later, `iwl_rfi_supported()` is the first switch to revisit.
