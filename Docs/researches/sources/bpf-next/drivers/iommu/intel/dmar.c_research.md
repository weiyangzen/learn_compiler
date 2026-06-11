# Research: sources/bpf-next/drivers/iommu/intel/dmar.c

Source group: `group-002050-7aa4a58bb072`
Grouped report: `Docs/researches/groups/group-002050-7aa4a58bb072_research.md`

## `sources/bpf-next/drivers/iommu/intel/dmar.c`

Purpose: ACPI DMAR discovery, validation, device-scope tracking, IOMMU unit allocation, queued invalidation management, fault interrupt plumbing, and DMAR hotplug via ACPI `_DSM`. This is the hardware-discovery and low-level control plane for Intel VT-d units.

Important symbols/configuration:
- Global topology/state: `DECLARE_RWSEM(dmar_global_lock)`, `LIST_HEAD(dmar_drhd_units)`, `dmar_tbl`, `dmar_dev_scope_status`, `dmar_seq_ids`.
- ACPI parsing pipeline: `dmar_walk_remapping_entries()`, `parse_dmar_table()`, per-record handlers like `dmar_parse_one_drhd()`, `dmar_parse_one_rhsa()`, `dmar_parse_one_andd()`.
- Device-scope maintenance: `dmar_alloc_dev_scope()`, `dmar_insert_dev_scope()`, `dmar_remove_dev_scope()`, PCI notifier path via `dmar_pci_bus_notifier()`.
- IOMMU allocation/mapping: `alloc_iommu()`, `map_iommu()`, `free_iommu()`. These read capability registers, size MMIO apertures, allocate sequence IDs, initialize locks/IDAs, and register sysfs/iommu core objects for hotplugged active units.
- Queued invalidation core: `qi_submit_sync()`, `dmar_enable_qi()`, `dmar_disable_qi()`, `qi_check_fault()`, `qi_dump_fault()`, plus helpers to build/submit IEC/context/IOTLB/PASID-cache/device-IOTLB invalidations.
- Fault handling: `dmar_fault()` parses primary fault records and reports via `dmar_fault_do_one()`.
- Hotplug: `dmar_hotplug_insert()` / `dmar_hotplug_remove()` walk ACPI `_DSM` buffers and stage add/remove/release of DRHD/ATSR/RHSA/SATC resources.

Dependencies:
- ACPI DMAR table formats from `<linux/dmar.h>`.
- PCI bus enumeration/notifier APIs and x86 IRQ remapping support.
- Internal Intel VT-d helpers from `iommu.h`, `perf.h`, `trace.h`, `perfmon.h`, plus cross-file handlers like `dmar_parse_one_rmrr()`, `dmar_parse_one_atsr()`, `dmar_parse_one_satc()`, `dmar_iommu_notify_scope_dev()`, `dmar_ir_hotplug()`, `dmar_iommu_hotplug()`.

Integration role:
- `detect_intel_iommu()` installs `intel_iommu_init` / `intel_iommu_shutdown` into x86 init hooks after validating DRHD MMIO regions.
- `dmar_table_init()`, `dmar_dev_scope_init()`, and `dmar_register_bus_notifier()` are consumed by `iommu.c` during full driver bring-up.
- This file owns active-unit lifetime and queue/fault MMIO operations that higher-level domain logic in `iommu.c` depends on.

Risks:
- Firmware trust boundary is central; multiple BIOS workarounds and taint paths show malformed DMAR tables are expected.
- Locking is subtle: global rwsem for process context, RCU for interrupt context, raw spinlocks for MMIO/QI paths.
- `qi_submit_sync()` busy-waits under interrupt-disabled regions and retries on abort conditions; correctness depends on queue accounting and fault recovery.
- Hotplug rollback is multi-stage and error-prone because DRHD/ATSR/RHSA/SATC additions are partially ordered.

Study notes:
- Start with `parse_dmar_table()` and `dmar_parse_one_drhd()` to understand how ACPI entries become `dmar_drhd_unit` + `intel_iommu`.
- Then read `qi_submit_sync()` with `qi_check_fault()`; it is the core synchronization primitive behind modern invalidation.
- Fault reason decoding tables are a compact reference for legacy, scalable-mode, and interrupt-remap fault classes.
