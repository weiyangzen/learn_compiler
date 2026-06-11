## `sources/bpf-next/drivers/gpu/drm/drm_drv.c`

- **Purpose:** Core DRM device/lifecycle implementation. This file owns global DRM core startup/shutdown, `struct drm_device` initialization and refcounting, minor node allocation/registration, userspace publication/unpublication, hot-unplug protection, internal pseudo-fs inode setup for mmap bookkeeping, and a few compatibility/auxiliary hooks such as wedged-device uevents and cgroup memory-region registration.
- **Important symbols/configuration:**
  - Global state: `drm_minors_xa`, `drm_core_init_complete`, `drm_unplug_srcu`, pseudo-fs state `drm_fs_mnt`/`drm_fs_cnt`.
  - Minor management: `drm_minor_get_xa()`, `drm_minor_get_slot()`, `drm_minor_alloc()`, `drm_minor_register()`, `drm_minor_unregister()`, `drm_minor_acquire()`, `drm_minor_release()`.
  - Device lifetime: `drm_dev_init()`, `__devm_drm_dev_alloc()`, `__drm_dev_alloc()`, `drm_dev_alloc()`, `drm_dev_get()`, `drm_dev_put()`, `drm_dev_release()`, deprecated `drm_put_dev()`.
  - Publication/unpublication: `drm_dev_register()`, `drm_dev_unregister()`, `drm_dev_unplug()`, `drm_dev_enter()`, `drm_dev_exit()`.
  - Aux: `drm_dev_set_dma_dev()`, `drm_dev_wedged_event()`, `drmm_cgroup_register_region()`, `create_compat_control_link()`.
  - Core init: `drm_core_init()`, `drm_core_exit()`, `drm_stub_open()`, `drm_stub_fops`.
  - Feature gating is heavily driven by `DRIVER_COMPUTE_ACCEL`, `DRIVER_RENDER`, `DRIVER_MODESET`, `DRIVER_GEM`; accel support is additionally compiled under `CONFIG_DRM_ACCEL`.
  - Minor numbering preserves legacy ranges for primary/render, with accel on its own major-space and overflow handled through `DRM_EXTENDED_MINOR_LIMIT`.
- **Dependencies:** Linux device model (`get_device`, `device_add`, `device_del`), xarray, SRCU, pseudo-fs/inode helpers, sysfs/debugfs, GEM init, modeset registration, panic/sysrq helpers, accel core, cgroup device-memory accounting, and the driver’s `struct drm_driver` callbacks (`load`, `unload`, `release`, `fops`, `dumb_*` elsewhere).
- **Integration role:** This is the central handoff point between a DRM driver and the rest of the kernel. Drivers allocate/init a `drm_device` here, register minors to expose user-facing nodes, rely on refcounted teardown, and use the unplug/SRCU path to make hot-removal race-safe while existing file descriptors may still exist.
- **Risks / sharp edges:**
  - `drm_dev_register()` still supports deprecated `driver->load`, but calls it after device nodes are exposed; the comment explicitly flags this as a race-prone compatibility path.
  - `drm_dev_unplug()` flips `dev->unplugged` before later shutdown paths; comments note this can suppress protected disable paths if drivers overuse `drm_dev_enter()/exit()`.
  - Minor allocation/registration is split across allocation, sysfs/debugfs setup, and xarray publication; ordering matters because lookups only become valid after `xa_store(minor, ...)`.
  - `drm_minor_acquire()` guarantees object lifetime via `drm_dev_get()`, not hardware liveness; callers still need unplug-aware critical sections.
  - Compatibility `controlD*` links exist only for legacy userspace probing and can mislead readers into expecting a real control node.
- **Study notes:**
  - Read this as the canonical `drm_device` state machine: `drm_dev_init()` -> subsystem init -> `drm_dev_register()` -> runtime -> `drm_dev_unregister()`/`drm_dev_unplug()` -> final `drm_dev_put()`.
  - The internal pseudo-fs inode exists specifically to back DRM mmap address spaces; that explains why `dev->anon_inode` is created early and unmapped on unplug.
  - `drm_stub_open()` is the top-level char-device dispatcher: global major registration lands here first, then it swaps in the real driver `fops` from the looked-up minor.

## `sources/bpf-next/drivers/gpu/drm/drm_dumb_buffers.c`

- **Purpose:** Implements the generic DRM “dumb buffer” API used by simple userspace/KMS clients to allocate scanout-capable buffers without driver-specific allocation ioctls.
- **Important symbols/configuration:**
  - Size helpers: `drm_mode_align_dumb()` and exported `drm_mode_size_dumb()`.
  - IOCTL backends: `drm_mode_create_dumb()`, `drm_mode_create_dumb_ioctl()`, `drm_mode_mmap_dumb_ioctl()`, `drm_mode_destroy_dumb()`, `drm_mode_destroy_dumb_ioctl()`.
  - Driver hooks: requires `dev->driver->dumb_create`; optionally uses `dev->driver->dumb_map_offset`, otherwise falls back to `drm_gem_dumb_map_offset()`. Destroy goes through GEM handle deletion unless a non-GEM driver overrides elsewhere.
  - Format sizing uses `drm_driver_color_mode_format()`, `drm_format_info()`, and `drm_format_info_min_pitch()`, with compatibility fallbacks for legacy/odd `bpp` values.
- **Dependencies:** DRM mode structs (`drm_mode_create_dumb`, `drm_mode_map_dumb`, `drm_mode_destroy_dumb`), FourCC/format metadata, GEM handle/map helpers, core driver feature tables, and kernel overflow/alignment helpers (`check_mul_overflow`, `ALIGN`, `PAGE_ALIGN`, `DIV_ROUND_UP`).
- **Integration role:** This file sits between generic dumb-buffer UAPI and per-driver backing-store allocation. It validates user input, computes safe pitch/size defaults, normalizes outputs, and then dispatches to driver/GEM-specific object creation and mmap offset setup.
- **Risks / sharp edges:**
  - Dumb buffers are intentionally limited to simple scanout/storage; comments explicitly warn they are not suitable as a generic GPU-acceleration allocation API.
  - Compatibility behavior for unknown `bpp` values guesses sizes instead of rejecting them; that preserves old userspace but can over-allocate.
  - The legacy overflow checks in `drm_mode_create_dumb()` are 32-bit oriented and conservative; drivers still need to validate their own hardware constraints.
  - `drm_mode_align_dumb()` rejects non-page-aligned `hw_size_align`, so drivers with unusual alignment rules must fit within that constraint.
- **Study notes:**
  - `drm_mode_size_dumb()` is the main reusable helper for drivers: it converts color mode or fallback `bpp` into pitch/size and then enforces hardware/page alignment.
  - The ioctl wrappers deliberately zero output fields on error, both before driver entry and after failure, to avoid leaking stale userspace input or uninitialized driver outputs.
  - The mmap path is purely about establishing an offset in DRM’s address space; actual buffer object lifetime remains tied to the GEM handle returned by `dumb_create`.
