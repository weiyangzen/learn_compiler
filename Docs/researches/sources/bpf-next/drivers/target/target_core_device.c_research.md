# Research: sources/bpf-next/drivers/target/target_core_device.c

Source group: `group-003357-65d2172a94d0`
Grouped report: `Docs/researches/groups/group-003357-65d2172a94d0_research.md`

## `sources/bpf-next/drivers/target/target_core_device.c`
- Purpose: core TCM device/LUN plumbing. This file maps incoming commands to `se_lun`/`se_device`, manages per-initiator LUN ACL entries (`se_dev_entry`), creates and configures devices via backend ops, and handles generic passthrough CDB routing.
- Important symbols: global `device_mutex` + `devices_idr` guard configured device enumeration; `lun0_hba`/`g_lun0_dev` back the virtual LUN0 path; `transport_lookup_cmd_lun()` and `transport_lookup_tmr_lun()` resolve frontend LUNs to runtime objects; `core_enable_device_list_for_node()` / `core_disable_device_list_for_node()` manage `se_dev_entry` lifetimes and UA updates; `target_alloc_device()`, `target_configure_device()`, `target_free_device()` are the generic backend lifecycle; `passthrough_parse_cdb()` selectively emulates REPORT LUNS and reservation commands.
- Dependencies/configuration: heavily depends on `target_core_internal.h` contracts, ALUA/PR/UA helpers, backend `target_backend_ops`, configfs/device release ordering, RCU, `percpu_ref`, `kref`, and per-cpu stats structures.
- Integration role: this is the bridge between configfs-created topology and live I/O execution. Fabric code populates ACL/LUN mappings, then command paths here attach `se_cmd` to the correct `se_lun`/`se_device` and enforce RO / virtual-LUN0 semantics.
- Risks: object lifetime is subtle. `se_lun` access mixes RCU with `percpu_ref_tryget_live()`, and `se_dev_entry` removal waits on `pr_kref` completion before `call_rcu()`. Mapping replacement during dynamic-to-explicit ACL conversion is easy to break. `target_configure_device()` inserts into `devices_idr` before full setup, so callers must honor `target_dev_configured()`.
- Study notes: virtual LUN0 is intentionally read-only except device-to-host / no-data commands; `se_dev_align_max_sectors()` rounds hardware limits down to page-aligned transfer sizes; `target_to_linux_sector()` converts target block units to 512-byte Linux sectors; passthrough reservation behavior depends on both `emulate_pr` and `TRANSPORT_FLAG_PASSTHROUGH_PGR`.
