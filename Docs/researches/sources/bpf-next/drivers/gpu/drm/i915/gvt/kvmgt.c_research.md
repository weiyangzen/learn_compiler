# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/kvmgt.c

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/kvmgt.c`
Purpose: mediated-device/VFIO integration layer for Intel GVT with KVM. It creates and registers vGPU VFIO devices, handles VFIO region/ioctl/read/write/mmap/IRQ operations, manages guest DMA pinning/mapping caches, page tracking notifier hookup, and global GVT device initialization/teardown/service-thread lifecycle.

Important symbols/configuration: VFIO offset macros, `struct vfio_region`, `struct vfio_edid_region`, `struct gvt_dma`, `intel_vgpu_read()/write()/mmap()/ioctl()`, `intel_vgpu_open_device()/close_device()`, `intel_gvt_dma_map_guest_page()`, `intel_gvt_page_track_add/remove()`, `intel_gvt_init_device()/clean_device()`, `gvt_service_thread()`. Device info is initialized in `init_device_info()` with fixed sizes like `mmio_size = 2 MiB`, `gtt_start_offset = 8 MiB`, `gtt_entry_size = 8`.

Dependencies/integration: bridges VFIO/mdev/KVM APIs with core GVT modules: MMIO (`intel_vgpu_emulate_mmio_*`), config space, GGTT, opregion/EDID regions, IRQ injection, scheduler service requests, firmware/MMIO/GTT/command parser initialization, idle vGPU creation. It is the main entry point that wires the subsystem into the kernel via `module_init()` and `mdev_register_driver()`.

Risks: lots of user/kernel boundary handling. Region indexing and offset math must stay exact. DMA cache correctness depends on refcounting and matching unmap paths; bugs can leak pins or DMA mappings. `intel_vgpu_read()`/`write()` collapse all copy failures to `-EFAULT`, which can hide underlying emulation errors. INTx methods are stubs, so functionality depends on MSI/eventfd. Concurrency is nontrivial: `gvt->lock`, `sched_lock`, `cache_lock`, `vgpu_lock`, KVM track callbacks, and service thread interactions all coexist.

Study notes: read this in layers: VFIO region surface, DMA cache/page tracking, per-vGPU lifecycle, then global GVT device lifecycle. The service thread is the async control plane for scheduling and vblank emulation.
