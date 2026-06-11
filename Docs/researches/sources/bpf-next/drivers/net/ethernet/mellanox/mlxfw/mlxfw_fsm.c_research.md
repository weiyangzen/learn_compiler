# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_fsm.c

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_fsm.c`
Purpose: generic firmware-flash state machine runner over device callbacks and MFA2 components. Important symbols: `mlxfw_fsm_state_wait()`, `mlxfw_fsm_reactivate()`, `mlxfw_flash_component(s)()`, `mlxfw_firmware_flash()`, error-to-errno tables and extack helpers. Dependencies/integration: consumes `mlxfw_dev_ops`, `devlink_flash_update_status_notify()`, and MFA2 component iterators. Risks/study notes: polling-based FSM waits have fixed timeout/interval; component download block size is aligned down to device constraints, and any mid-stream failure cancels the device FSM then releases the handle.
