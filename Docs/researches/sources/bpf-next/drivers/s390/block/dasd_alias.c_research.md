# Research: sources/bpf-next/drivers/s390/block/dasd_alias.c

Source group: `group-003151-74af66305604`
Grouped report: `Docs/researches/groups/group-003151-74af66305604_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_alias.c`

Purpose: PAV alias management for ECKD DASD. It tracks storage-server/LCU/group topology, decides when alias devices can service I/O for a base device, refreshes unit address configuration (UAC), and handles summary unit check recovery across all devices in an LCU.

Important symbols/configuration:
- Global topology root: `static struct alias_root aliastree`.
- Topology lookup/allocation: `_find_server`, `_find_lcu`, `_find_group`, `_allocate_server`, `_allocate_lcu`.
- Device lifecycle: `dasd_alias_make_device_known_to_lcu`, `dasd_alias_add_device`, `dasd_alias_remove_device`, `dasd_alias_disconnect_device_from_lcu`.
- UAC refresh: `read_unit_address_configuration`, `_lcu_update`, `lcu_update_work`, `_schedule_lcu_update`.
- Alias selection: `dasd_alias_get_start_dev` does simple round-robin via `group->next`.
- Summary unit check flow: `dasd_alias_handle_summary_unit_check`, `summary_unit_check_handling_work`, `reset_summary_unit_check`, `flush_all_alias_devices_on_lcu`.

Dependencies:
- Uses DASD core types and ECKD private UID information from `dasd_int.h` / `dasd_eckd.h`.
- Requires discipline `get_uid` support and CCW requests for PSF/RSSD and RSCK sequences.
- Uses Linux workqueues, delayed work, completions, list management, and spinlocks.
- Interacts with queue/device scheduling via `dasd_schedule_block_bh`, `dasd_schedule_device_bh`, `dasd_flush_device_queue`.

Integration role:
- This file is the policy/metadata layer enabling PAV/hyper-PAV load distribution for ECKD I/O.
- `dasd_alias_get_start_dev()` is the fast-path selection hook used per I/O; most other code exists to keep the LCU/group model correct.
- ERP code in `dasd_3990_erp.c` explicitly calls back into alias management when alias/base mappings appear stale.

Risks:
- Concurrency is complex: tree lock, per-LCU lock, workqueue cancellation, device references, and list movement are tightly coupled.
- `_schedule_lcu_update()` may defer refresh if no usable device is available; correctness depends on later re-trigger.
- `flush_all_alias_devices_on_lcu()` intentionally drops the LCU lock while flushing and then revalidates list position, so reasoning about list stability matters.
- UAC parsing drives PAV mode (`NO_PAV`, `BASE_PAV`, `HYPER_PAV`); stale or failed updates can force fallback to base-only behavior.
- `suborder_not_supported()` hard-codes interpretation of certain sense patterns for PSF suborder support.

Study notes:
- Follow the device through three states: known to LCU, active/inactive within LCU, then grouped into PAV baselist/aliaslist.
- UAC refresh is the core correctness mechanism; summary unit check recovery ultimately flushes alias I/O, resets state, unstops devices, and schedules a fresh UAC read.
- `dasd_alias_get_start_dev()` deliberately prefers correctness over aggressive balancing: it returns an alias only if load and stop/offline checks pass.
