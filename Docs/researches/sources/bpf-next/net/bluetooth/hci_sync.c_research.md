# Research: sources/bpf-next/net/bluetooth/hci_sync.c

Source group: `group-004033-743e287887f6`
Grouped report: `Docs/researches/groups/group-004033-743e287887f6_research.md`

## `sources/bpf-next/net/bluetooth/hci_sync.c`
This is the main synchronous HCI command/orchestration layer for BlueZ in-kernel controller management. It wraps raw HCI commands into blocking helpers, then builds higher-level controller workflows for init, power, advertising, scanning, discovery, privacy, connection setup/teardown, suspend/resume, and LE audio/broadcast procedures.

- Purpose: provide serialized request/response command execution (`__hci_cmd_sync*`, `hci_cmd_sync*`) and a queued work model (`hci_cmd_sync_submit/queue/run`) so complex state transitions can safely issue HCI commands against `struct hci_dev`.
- Important symbols:
  - Command core: `hci_cmd_sync_complete`, `hci_cmd_sync_alloc`, `hci_req_sync_run`, `__hci_cmd_sync_sk`, `__hci_cmd_sync_status_sk`.
  - Work queue API: `hci_cmd_sync_submit`, `hci_cmd_sync_queue[_once]`, `hci_cmd_sync_run[_once]`, lookup/dequeue/cancel helpers over `hdev->cmd_sync_work_list`.
  - Controller lifecycle: `hci_dev_open_sync`, `hci_dev_close_sync`, `hci_power_on_sync`, `hci_power_off_sync`, `hci_powered_update_sync`, `hci_reset_sync`.
  - Init pipelines: `hci_init0..4`, `br_init1/2`, `le_init2/3/4`, all consumed by `hci_init_stage_sync`.
  - Major state machines: advertising (`hci_*adv*`), passive/active scan (`hci_passive_scan_sync`, `hci_active_scan_sync`), discovery (`hci_start_discovery_sync`, `hci_stop_discovery_sync`), accept/resolving list management, suspend/resume, LE connection/broadcast sync.
- Dependencies/config:
  - Deeply tied to `hci_core.h` state bits and `struct hci_dev` fields (`flags`, workqueues, request waitqueue, adv/scanning/discovery state, command capability bitmaps).
  - Uses mgmt callbacks (`mgmt_*`), EIR builders, SMP RPA generation, MSFT/AOSP vendor hooks, debugfs, LED hooks, and many HCI opcodes/events.
  - Capability/quirk gating is pervasive: `ext_adv_capable`, `ll_privacy_capable`, `use_ext_scan`, `use_ext_conn`, `HCI_QUIRK_*`.
- Integration role: this file is effectively the kernel Bluetooth controller policy engine. Most exported helpers are the boundary used by other Bluetooth subsystems to request serialized controller actions without open-coding HCI transaction logic.
- Risks:
  - Concurrency is subtle: callers must respect `hdev->req_lock`; internal flows also mix `hdev->lock`, mutexes, spinlocks, delayed work, and waitqueues.
  - Many paths depend on sentinel behavior like `ERR_PTR(-ENODATA)` for status-only completions; misuse can silently treat success as “no payload”.
  - Advertising/scanning/privacy interactions are complex and branch on controller capabilities; regressions are likely in edge cases like suspend, simultaneous roles, or ext/legacy advertising transitions.
  - Response parsing is minimal in places and assumes correct event routing/lengths.
- Study notes:
  - Start with the request core, then the `hci_init*` stage tables, then power-on/off flows.
  - Track legacy vs extended advertising/scanning as separate subgraphs.
  - Map exported APIs to their queueing behavior: immediate blocking helpers vs deferred `cmd_sync_work`.
  - Pay attention to how own address type, RPA generation, accept list, and resolving list are coordinated.
