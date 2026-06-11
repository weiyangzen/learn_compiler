## `sources/bpf-next/drivers/iommu/intel/debugfs.c`

Purpose: debugfs exposure for Intel VT-d runtime state. It dumps raw IOMMU registers, root/context/PASID translation structures, per-device domain page tables, queued invalidation contents, interrupt-remapping tables, and latency instrumentation. This is diagnostic code, not policy code.

Important symbols/configuration:
- `iommu_regs_32[]` / `iommu_regs_64[]`: curated register lists used by `iommu_regset_show()`.
- `struct tbl_walk`: transient state threaded through table walkers and `seq_file->private`.
- `dmar_translation_struct_show()`, `domain_translation_struct_show()`: dump root/context/PASID/page-table state; scalable mode is detected via `DMAR_RTADDR_REG & DMA_RTADDR_SMT`.
- `pgtable_walk_level()`: recursive walk of VT-d second-stage page tables using `dma_pte_present()` / `dma_pte_superpage()`.
- `invalidation_queue_show()` and `ir_translation_struct_show()` are gated by hardware capability bits; interrupt-remap dump is additionally under `CONFIG_IRQ_REMAP`.
- `dmar_perf_latency_write()`: control plane for latency counters; accepts `0..3` to disable or enable specific invalidation latency classes.

Dependencies:
- Linux debugfs/seq_file APIs and PCI helpers.
- Intel VT-d structures/helpers from `iommu.h`, `pasid.h`, `perf.h`.
- Global IOMMU iteration macros and lock discipline from the core driver.
- Uses `phys_to_virt()` on VT-d tables, so it assumes the driver’s page-table memory is directly kernel accessible.

Integration role:
- Initialized by `intel_iommu_debugfs_init()`.
- Per-device and per-`{device,pasid}` directories are created/removed by `intel_iommu_debugfs_create_dev[_pasid]()` and corresponding remove helpers, tying this file to probe/attach/PASID lifecycle in `iommu.c`.

Risks:
- Debug walks race conceptually with page-table teardown/unmap; comments explicitly note unmap races are not fully solved.
- Several dumps rely on current hardware mode/capability bits and raw table format; mismatches would produce misleading diagnostics.
- `m->private` is repurposed during table walking, so callers must keep sequencing strict.

Study notes:
- Good map of how legacy versus scalable mode diverge in root/context/PASID layout.
- `domain_translation_struct_show()` is the best entry point for understanding how context entries and PASID entries are decoded into a page-table root.
- Latency debugfs hooks connect directly to queued invalidation timing support from `perf.h`.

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

## `sources/bpf-next/drivers/iommu/intel/iommu.c`

Purpose: main Intel IOMMU driver implementation above raw DMAR discovery. It handles device-to-IOMMU lookup, domain allocation/attachment, PASID/ATS/PRI enablement, root/context programming, translation enable/disable, reserved regions, sysfs exposure, suspend/resume, hotplug add/remove integration, and multiple firmware/platform quirks.

Important symbols/configuration:
- Driver-global knobs: `dmar_disabled`, `intel_iommu_sm`, `intel_iommu_enabled`, `intel_iommu_superpage`, `disable_igfx_iommu`, `iommu_skip_te_disable`, `force_on`, `no_platform_optin`.
- Domain/resource lists: `dmar_rmrr_units`, `dmar_atsr_units`, `dmar_satc_units`.
- Device lookup and tracking: `device_lookup_iommu()`, per-IOMMU RID rbtree helpers, `probe_device()` lifecycle (`intel_iommu_probe_device()`, `intel_iommu_probe_finalize()`, `intel_iommu_release_device()`).
- Translation structures: `iommu_context_addr()`, `iommu_alloc_root_entry()`, `iommu_set_root_entry()`, `domain_context_mapping_one()`, `context_setup_pass_through()`.
- Bring-up/shutdown: `intel_iommu_init()`, `init_dmars()`, `intel_disable_iommus()`, `intel_iommu_shutdown()`.
- Domain model:
  - Blocking domain: `blocking_domain`.
  - Identity domain: `identity_domain`.
  - First-stage and second-stage paging domains via `intel_iommu_domain_alloc_first_stage()` / `intel_iommu_domain_alloc_second_stage()`.
  - Compatibility gates in `paging_domain_compatible_*()`.
- PASID path: `domain_add_dev_pasid()`, `intel_iommu_set_dev_pasid()`, `domain_remove_dev_pasid()`.
- IOPF/PRI path: `intel_iommu_enable_iopf()`, `intel_iommu_disable_iopf()`.
- Sysfs attributes: version, address, cap, ecap, domain counts under group `intel-iommu`.
- Quirk hooks: graphics disable, forced RWBF, Calpella shadow GTT, skip-TE-disable, Tylersburg ISOCH, extra devTLB flush.

Dependencies:
- Relies heavily on `iommu.h` helpers/macros and many companion units not shown (`pasid.*`, PRQ/page-response, cache-tag flushing, nested/SVA code, perfmon).
- Uses generic page-table backends through `struct pt_iommu_x86_64` and `struct pt_iommu_vtdss`.
- Consumes discovery/lifetime services from `dmar.c`.

Integration role:
- This is the `struct iommu_ops intel_iommu_ops` provider exposed to the Linux IOMMU core.
- It bridges firmware-described VT-d hardware to runtime device/domain operations, and wires debugfs creation to device/PASID lifecycle.
- It is also where hardware capabilities become user-visible policy: default domain type, cache coherency enforcement, dirty tracking, pass-through, ATS/PRI/PASID enablement.

Risks:
- Complex state machine across legacy mode, scalable mode, pass-through, first-stage, second-stage, nested, SVA, copied kdump tables, and real DMA subdevices.
- Many operations depend on exact ordering of context/PASID writes, cache flushes, and translation invalidation.
- Error unwinding is deep in attach/PASID/hotplug paths; partial setup can leave blocking state, cache-tag state, or IOPF state needing rollback.
- Numerous platform quirks intentionally weaken normal behavior for broken firmware/hardware, so observed runtime behavior may be highly platform-specific.

Study notes:
- For attach flow, read `intel_iommu_attach_device()` -> `paging_domain_compatible()` -> `dmar_domain_attach_device()`.
- For scalable mode, follow `intel_iommu_probe_device()` allocation of PASID tables, then `intel_pasid_setup_sm_context()` and `intel_iommu_set_dev_pasid()`.
- `intel_iommu_init()` is the top-level boot sequence tying together DMAR parsing, debugfs, root-table install, fault IRQs, and final TE enable.

## `sources/bpf-next/drivers/iommu/intel/iommu.h`

Purpose: shared Intel VT-d private header. It defines MMIO register offsets, capability decoders, invalidation descriptor layouts, key driver data structures, inline helpers for context/page-table manipulation, and cross-file function contracts.

Important symbols/configuration:
- VT-d geometry/constants: `VTD_PAGE_*`, `VTD_STRIDE_SHIFT`, address-width helpers, `agaw_to_level()`, `width_to_agaw()`, `pfn_level_offset()`.
- Register map: `DMAR_*_REG` constants for version/capability/global command/status, root/context/IQ/IR/PRQ/perf/enhanced-command regions.
- Capability decoders: `cap_*`, `ecap_*`, `pcap_*`, plus mode predicates `sm_supported()`, `pasid_supported()`, `ssads_supported()`, `nested_supported()`.
- Invalidation encodings: `DMA_TLB_*`, `DMA_CCMD_*`, `QI_*`, `struct qi_desc`, `struct q_inval`, `qi_desc_*()` builders.
- Core structs:
  - `struct intel_iommu`: per-unit hardware/software state.
  - `struct dmar_domain`: driver-private domain with page-table union, attached-IOMMU xarray, device/PASID/cache-tag tracking, nested relationships.
  - `struct device_domain_info`: per-device VT-d state including ATS/PRI/PASID flags and debugfs link.
  - `struct dev_pasid_info`, `struct iommu_domain_info`, `struct cache_tag`, `struct iommu_pmu`.
- Context/root helpers: `context_set_*()`, `context_clear_present()`, `context_domain_id()`, `context_set_sm_*()`, copied-context bitmap helpers.
- Cross-file API surface: declarations for QI, domain attach/detach, cache-tag flushing, PRQ/page response, nested/SVA, debugfs, and capability queries.

Dependencies:
- Linux core headers for IOMMU, PCI, perf, xarray, IDA, generic page-table IOMMU backends, x86-specific DMAR/IO helpers.
- Function declarations assume companion implementation spread across `dmar.c`, `iommu.c`, PASID/SVM/cache-tag/perf files.

Integration role:
- This header is the ABI between the Intel VT-d driver source files. It centralizes hardware encoding/decoding so `dmar.c`, `iommu.c`, and debug/perf/PASID code share identical register and descriptor semantics.

Risks:
- Many helpers update packed hardware fields with plain OR/mask operations; misuse or failure to clear old bits can corrupt live entries.
- `IOMMU_WAIT_OP` panics on timeout, so incorrect conditions or broken hardware become fatal.
- Inline capability predicates drive major mode decisions; any bug here changes attach, invalidation, and page-table semantics across the driver.

Study notes:
- Treat this file as the glossary for the rest of the subsystem.
- The most useful anchors are `struct intel_iommu`, `struct dmar_domain`, the `cap_*` / `ecap_*` macros, and `qi_desc_*()` helpers.
- The comments around reserved domain IDs (`FLPT_DEFAULT_DID`, `IDA_START_DID`) explain an important policy split between first-level/pass-through and second-level/nested usage.
