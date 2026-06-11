# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_drv.c

Source group: `group-001789-86fc15e1991e`
Grouped report: `Docs/researches/groups/group-001789-86fc15e1991e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_drv.c`
- Purpose: Top-level DRM/PPCI driver entry point: module parameters, PCI probe/remove integration, PM callbacks, IOCTL dispatch, driver registration, and DRM driver metadata.
- Important symbols/configuration: Large module-param surface including `radeon_no_wb`, `radeon_modeset`, `radeon_agpmode`, `radeon_gart_size`, `radeon_dpm`, `radeon_runtime_pm`, `radeon_vm_size`, `radeon_use_pflipirq`, `radeon_auxch`, `radeon_si_support`, `radeon_cik_support`; probe path `radeon_pci_probe()`; PM ops `radeon_pmops_*`; ioctl wrapper `radeon_drm_ioctl()`; driver object `kms_driver`.
- Dependencies: Linux PCI/PM/module APIs, DRM core, GEM/PRIME paths, switcheroo, and device-management helpers such as `devm_drm_dev_alloc()`. It calls into `radeon_driver_load_kms()`/`unload_kms()` implemented elsewhere.
- Integration role: This is the external ABI/control boundary. It decides whether the radeon driver owns a device, exposes IOCTLs and dumb-buffer entry points, and routes system/runtime PM into `radeon_suspend_kms()` and `radeon_resume_kms()`.
- Risks: Support split with amdgpu for SI/CIK hardware is policy-driven and configurable; mis-set module params can disable support entirely. Runtime PM is PX-only and explicitly forbids non-PX devices. Failure unwind in probe is shallow: after `radeon_driver_load_kms()` failure it only disables the PCI device.
- Study notes: Use this file to map module parameters to behavior in other files. The KMS version history comments also show the user-visible ioctl/ABI evolution and where compatibility constraints likely come from.
