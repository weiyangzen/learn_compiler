# Research: sources/bpf-next/drivers/scsi/hpsa.h

Source group: `group-003207-09104e54825d`
Grouped report: `Docs/researches/groups/group-003207-09104e54825d_research.md`

## `sources/bpf-next/drivers/scsi/hpsa.h`
Purpose: core public header for the HP Smart Array `hpsa` driver. It defines the controller/device in-memory model, controller capability/event flags, MMIO register offsets, timeouts, SAS topology helpers, and the access-method vtable used to abstract several firmware transport modes.

Important symbols/configuration:
- `struct access_method` is the key transport abstraction: `submit_command`, `set_intr_mask`, `intr_pending`, `command_completed`.
- `struct hpsa_scsi_dev_t` models one discovered logical/physical device, including addressing (`scsi3addr`, `sas_address`), inquiry/VPD-derived identity, queue depth tracking, RAID offload fields, and links to physical members via `phys_disk[]`.
- `struct ctlr_info` is the main controller state object: PCI/MMIO state, command pools, scatter-gather pools, reply queues, workqueues, event bits, task-management capability bits, device table, heartbeat/lockup monitoring, reset coordination, and SAS host topology.
- Register/timeout constants are hardware-facing ABI: SA5 request/reply ports, interrupt bits, performant mode doorbells, I/O accelerator queue offsets, bus IDs, reset/retry timings.

Dependencies:
- Pulls in `<scsi/scsicam.h>` and relies on types/macros defined in `hpsa_cmd.h` such as `CommandList`, `ErrorInfo`, `CfgTable`, `raid_map_data`, `MAX_REPLY_QUEUES`, `RAID_MAP_MAX_ENTRIES`, `ReportLUNdata`.
- Uses standard kernel primitives heavily: `atomic_t`, `spinlock_t`, `wait_queue_head_t`, `delayed_work`, `mutex`, DMA/MMIO helpers, SAS transport objects.

Integration role:
- Inline static functions implement concrete access methods for SA5/SA5B/performant/ioaccel modes, then populate `struct access_method` instances such as `SA5_access`, `SA5_ioaccel_mode2_access`, `SA5_performant_access_no_read`.
- `struct board_type` binds `board_id` and `product_name` to an access method, making this header the central hardware dispatch definition.

Risks:
- Inline MMIO sequences depend on exact flush ordering via `readl()` after `writel()`.
- Reply queue logic (`wraparound`, `current_entry`, `max_commands`) is sensitive to off-by-one or stale firmware state.
- Many layout-critical fields and bitflags are shared with firmware; silent breakage is possible if packing or field widths change.
- `struct ctlr_info` is large and concurrency-heavy; many fields require strict lock/atomic discipline.

Study notes:
- Read this together with `hpsa_cmd.h`: `hpsa.h` owns runtime/controller policy, while `hpsa_cmd.h` defines firmware command/config wire formats.
- The transport split is the main architectural idea: legacy FIFO completion, performant reply queues, and ioaccel mode 1/2 all present one common interface to the rest of the driver.
