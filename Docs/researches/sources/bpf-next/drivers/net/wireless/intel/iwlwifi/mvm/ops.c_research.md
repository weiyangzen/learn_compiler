# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ops.c

Source group: `group-002817-c7f42fad7e6a`
Grouped report: `Docs/researches/groups/group-002817-c7f42fad7e6a_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ops.c`

Purpose: module/opmode entrypoint and glue layer. It registers the MVM opmode, initializes/shuts down `struct iwl_mvm`, configures transport-facing callbacks, dispatches firmware RX notifications, manages MEI/CSME integration, and handles error/reset/rfkill/device lifecycle hooks.

Important symbols/configuration:
- `iwlmvm_mod_params.power_scheme` is the exposed module parameter defined here.
- `iwl_op_mode_mvm_start()` is the main bring-up path: allocates `ieee80211_hw`, initializes `mvm`, selects MLD vs non-MLD ops, derives rate API version consistency, configures transport fields, allocates scan command buffer, initializes thermal/time sync/MEI, and calls `iwl_mvm_start_get_nvm()` then `iwl_mvm_start_post_nvm()`.
- `iwl_mvm_start_get_nvm()` prefers MEI-provided NVM when CSME owns the NIC, else starts HW, runs init ucode, initializes MCC/LAR, then stops the device again.
- RX dispatch is table-driven via `iwl_mvm_rx_handlers[]`, where each handler includes command ID, minimum payload size, and execution context (`SYNC`, `ASYNC_LOCKED`, `ASYNC_UNLOCKED`, `ASYNC_LOCKED_WIPHY`).
- Async notifications are copied into `struct iwl_async_handler_entry` and drained by worker/wiphy_work paths.
- Error/debug plumbing includes sanitize hooks (`iwl_mvm_sanitize_ops`) to scrub keys/secret memory from dumps.

Dependencies:
- Sits on all major subsystems: transport, fw runtime, notification wait, rate control, NVM, thermal, phy db, scan, mac80211 registration, MEI callbacks, debug infrastructure.
- Uses many helper APIs declared in `mvm.h` and surrounding iwlwifi code.

Integration role:
- This is the MVM opmode’s control plane. It ties transport callbacks to mac80211-facing logic and orchestrates lifecycle from module load through firmware RX, restart, and unload.
- It exposes the command-name arrays (`iwl_mvm_groups`) used for debugging/KUnit.

Risks:
- RX handler context choice is correctness-critical; wrong classification can deadlock on `mvm->mutex`/wiphy lock or race against teardown.
- Bring-up has multiple ownership modes (normal vs CSME-owned), so partial initialization states are valid and must be cleaned carefully.
- Rate API version checks are defensive; mixed-version firmware support is rejected early.
- Queue-stop/wake logic depends on queue-to-sta/tid mappings and has separate old/new TX API behavior.

Study notes:
- Best reading order: module init/exit, `iwl_op_mode_mvm_start()`, `iwl_mvm_start_get_nvm()`, RX handler table, async worker machinery, then stop/error/reset paths.
- The RX table is a useful subsystem index for firmware notifications actually consumed by MVM.
