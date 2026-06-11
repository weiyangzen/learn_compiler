# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c`
- Purpose: top-level AMDGPU DRM PCI driver entrypoint. This visible portion defines KMS ABI versioning, module parameters, PCI ID matching, probe/remove/shutdown paths, PM callbacks, file operations, ioctl dispatch table, and module init/exit.
- Important symbols/config: `KMS_DRIVER_{MAJOR,MINOR,PATCHLEVEL}` is the user/kernel ABI marker for the KMS wrapper; `enum AMDGPU_DEBUG_MASK` drives per-device debug toggles via `amdgpu_init_debug_options()`. The file exports a very large module-param surface (`amdgpu_*`) covering VM, power, display, reset, scheduler, RAS, user queue, runtime PM, and legacy SI/CIK enablement.
- Device binding/integration: `pciidlist[]` maps PCI IDs to `CHIP_*`/flag tuples; `amdgpu_unsupported_pciidlist[]` hard-excludes older devices handled by other drivers. `amdgpu_pci_probe()` gates on firmware-only modeset rules, experimental-hardware opt-in, SME incompatibility on Raven, SI/CIK ownership with `radeon`, then allocates a DRM device and calls `amdgpu_driver_load_kms()`, `drm_dev_register()`, XCP registration, KFD client creation, fbdev client setup, and debugfs init.
- Power-management role: `amdgpu_pm_ops` wires system suspend/hibernate/runtime PM into `amdgpu_device_prepare/suspend/resume/complete`. Runtime suspend blocks on connected displays, active CRTCs/DPMS, live user queues, and non-empty rings before entering PX/BOCO/BACO/BAMACO-specific flows.
- Userspace ABI surface: `amdgpu_driver_kms_fops`, `amdgpu_drm_ioctl()`, and `amdgpu_ioctls_kms[]` expose GEM/VM/context/CS/info/userq ioctls. `amdgpu_drm_ioctl()` wraps all ioctls with runtime PM get/put, so ioctl reachability depends on device power state.
- Risks/study notes: the parameter matrix is large and many are `_unsafe`, so boot-time behavior is highly configuration-dependent. Probe/remove and PM paths combine DRM, PCI, ACPI, runtime PM, KFD, XCP, and fbdev sequencing; ordering bugs here can strand fences, prevent BACO entry, or race unplug/suspend. The PCI table and ASIC quirk table are pure data but are critical ABI/hardware enablement points.
