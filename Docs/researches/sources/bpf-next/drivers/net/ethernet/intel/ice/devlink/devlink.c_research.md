# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/devlink/devlink.c

Source group: `group-002494-ec8cf0a4eb8f`
Grouped report: `Docs/researches/groups/group-002494-ec8cf0a4eb8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/devlink/devlink.c`
- Purpose: main devlink integration for the `ice` PF/SF driver. It exposes firmware/device version info, reload flows, devlink params, devlink-rate Tx scheduler control, devlink regions for NVM/shadow RAM/device caps, and allocation/registration helpers.
- Important symbols/configuration: `struct ice_info_ctx` caches pending flash component versions and discovered caps for `.info_get`; `ice_devlink_versions[]` plus `fixed/running/stored/combined` encode how devlink version keys are reported; `ice_devlink_ops` wires all supported callbacks; parameter tables `ice_dvl_rdma_params`, `ice_dvl_msix_params`, `ice_dvl_sched_params` define runtime/driverinit/permanent knobs.
- Dependencies: heavily uses `struct ice_pf`, `struct ice_hw`, scheduler tree types (`struct ice_sched_node`, `struct ice_port_info`), devlink core APIs, NVM/AQ helpers (`ice_acquire_nvm`, `ice_read_flat_nvm`, `ice_get_inactive_*`, `ice_aq_nvm_update_empr`), eswitch helpers, RDMA aux-device hooks, and port helpers declared in sibling devlink files.
- Integration role: this is the orchestration layer between kernel devlink ABI and driver internals. It bridges firmware state into user-visible metadata, turns devlink reload into driver/FW reset sequences, maps devlink-rate nodes onto the ICE Tx scheduler tree, and exposes raw regions for diagnostics and tooling.
- Risks: many paths mutate hardware state under multiple lock domains (`devl_lock`, `rtnl_lock`, `sched_lock`, NVM semaphores); `ice_devlink_nvm_read()` rejects `offset + size >= nvm_size`, so an exact end-of-region read is disallowed; rate-node creation/move paths assume scheduler topology and parent relationships are valid; several setters return success on `!node`, which avoids crashes but can hide missing private bindings.
- Study notes: follow `ice_devlink_info_get()` for version-report flow and pending-image fallback behavior; `ice_devlink_reload_down/up()` shows the full driver-reinit vs FW-activate split; the devlink-rate path centers on `ice_traverse_tx_tree()`, `ice_devlink_set_parent()`, and `ice_set_object_tx_*()` conversions from bytes/sec to Kbps.
