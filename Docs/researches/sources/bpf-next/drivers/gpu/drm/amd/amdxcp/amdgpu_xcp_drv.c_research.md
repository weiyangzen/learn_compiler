# Research: sources/bpf-next/drivers/gpu/drm/amd/amdxcp/amdgpu_xcp_drv.c

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdxcp/amdgpu_xcp_drv.c`
Purpose: manages a pool of lightweight platform-backed DRM devices for AMD XCP, with allocation, free, and global teardown helpers exported to other kernel code.

Important symbols/configuration:
- `MAX_XCP_PLATFORM_DEVICE` caps the pool at 64.
- `struct xcp_device` embeds `struct drm_device` and its owning `platform_device`.
- `amdgpu_xcp_driver` is a minimal DRM driver descriptor with `DRIVER_GEM | DRIVER_RENDER`.
- Global state: `pdev_num`, `xcp_dev[]`, `xcp_mutex`.
- Exported APIs: `amdgpu_xcp_drm_dev_alloc`, `amdgpu_xcp_drm_dev_free`, `amdgpu_xcp_drv_release`.

Dependencies:
- Linux module/platform-device/devres infrastructure and DRM core allocation helpers.
- Uses `guard(mutex)` locking style and `devm_drm_dev_alloc`.

Integration role:
- Provides an alloc/free abstraction for creating synthetic DRM render devices associated with AMD XCP partitions or similar subdevices.

Risks:
- `pdev_num` is `int8_t`; safe under the current max 64, but easy to overlook if the cap changes.
- The allocation path does not call DRM registration here; consumers must understand that this only allocates/devres-wraps the device.
- State is indexed by first free slot; external lifetime must match `amdgpu_xcp_drm_dev_free` or `amdgpu_xcp_drv_release` to avoid leaking platform devices.

Study notes:
- Follow the devres group open/release pattern: it is the main ownership mechanism around the platform device and DRM object.
- `module_exit` only tears down remaining allocated devices; there is no module init path in this file.
