# Research: sources/bpf-next/drivers/misc/mei/hbm.c

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hbm.c`
Purpose: implements the MEI Host Bus Message protocol state machine, request builders, and inbound dispatch for link bring-up, client enumeration, connect/disconnect, notifications, power gating, and DMA-related control paths.

Important symbols/configuration:
- `mei_hbm_start_req()`, `mei_hbm_start_wait()`, `mei_hbm_dispatch()` are the handshake core.
- `mei_hbm_config_features()` derives feature flags from negotiated HBM version into `dev->hbm_f_*`.
- `mei_hbm_prop_req()`, `mei_hbm_enum_clients_req()`, `mei_hbm_me_cl_add()` populate firmware client inventory.
- `mei_hbm_cl_res()` matches control responses to queued control callbacks in `dev->ctrl_rd_list`.
- Power/DMA helpers: `mei_hbm_pg()`, `mei_hbm_pg_enter_res()`, `mei_hbm_pg_exit_res()`, `mei_hbm_cl_dma_map_req()`, `mei_hbm_cl_dma_map_res()`.

Dependencies:
- Depends heavily on `struct mei_device` state and wait queues from `mei_dev.h`.
- Uses client helpers from `client.h` and HBM structure/constant definitions from `hbm.h`/`hw.h`.
- Sends transport messages via `mei_write_message()` and consumes payloads via `mei_read_slots()` indirectly through interrupt handling.

Integration role:
- Sits above hardware transports (`hw-me.c`, `hw-txe.c`) and below char-device/client logic.
- Drives transition from raw link reset to `MEI_HBM_STARTED`, enabling host-client objects and bus rescans.

Risks:
- State checking is strict; mismatched `dev_state`/`hbm_state` paths return `-EPROTO` and can force resets.
- Response matching for client DMA map/unmap scans `ctrl_rd_list` heuristically by pending op and mapping state, not by explicit response identifier.
- `mei_hbm_cl_res()` can return without waking a waiter if no matching callback is found.

Study notes:
- Read the `HOST_START_RES_CMD` branch first; it shows the full bring-up decision tree: capabilities -> DMA ring -> enumeration -> properties.
- The feature-gating logic is version-based, then capability response may further clear bits.
