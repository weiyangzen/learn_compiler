# Research: sources/bpf-next/drivers/iommu/intel/iommu.c

Source group: `group-002050-7aa4a58bb072`
Grouped report: `Docs/researches/groups/group-002050-7aa4a58bb072_research.md`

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
