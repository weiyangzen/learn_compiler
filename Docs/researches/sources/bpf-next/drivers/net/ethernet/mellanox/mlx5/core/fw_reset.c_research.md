# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fw_reset.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fw_reset.c`
- Purpose: handles firmware reset orchestration, especially synchronized PCI/FW update resets signaled through MFRL and general EQ events.
- Important symbols: `struct mlx5_fw_reset` owns flag bits, work items, timer, completion, chosen reset method, and result code. Work handlers implement request/unload/reload/now/abort flows.
- Dependencies: devlink params/reporting, fw tracer reload, timeout helpers, health polling/error-state helpers, SF table checks, PCI config/reset APIs, and EQ notifier infrastructure.
- Integration role: exposes user-visible reset controls (`mlx5_fw_reset_set_reset_sync`, live patch, wait/verify helpers) and reacts to firmware-generated sync-reset events. The code coordinates driver unload/reload with physical PCI reset actions such as link toggle or hot reset.
- Concurrency/state: reset state is tracked in bitflags (`RESET_REQUESTED`, `PENDING_COMP`, `RESET_IN_PROGRESS`, etc.) and driven by a singlethread workqueue plus a timer/delayed timeout. External reset requests may be NACKed based on policy, capability, or inability to lock devlink.
- Risks: sequencing is delicate. Health polling is stopped/restarted around reset windows; missed clears of `RESET_REQUESTED` would leave timers/work armed. `mlx5_sync_pci_reset()` depends on all sibling PCI functions matching expected device IDs, so mixed-function bridges block reset. Some flows set `RELOAD_REQUIRED` to recover after partial failures.
- Study notes: track the event lifecycle from `fw_reset_event_notifier()` to the specific work item, then to either unload/reload or immediate PCI reset. The distinction between firmware-initiated external resets and driver-initiated pending completion is important.
