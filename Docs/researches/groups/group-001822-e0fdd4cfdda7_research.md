## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_validate_shaders.c`
- Purpose: one-time validator for immutable VC4 shader BOs; enforces memory-safety constraints on QPU shaders because VC4 lacks an IOMMU, and builds relocation metadata for uniforms and texture samples.
- Important symbols: `vc4_shader_validation_state` tracks instruction pointer, branch targets, TMU setup state, live clamp/immediate facts, and uniform-address requirements; `vc4_validate_shader()` is the entry point returning `vc4_validated_shader_info`; `vc4_validate_branches()`, `check_instruction_writes()`, `check_instruction_reads()`, `validate_uniform_address_write()`, and `check_tmu_write()` implement the core policy.
- Key validation rules: only bounded TMU/direct reads are allowed; uniform-address writes must be unconditional ADDs with expected immediate offsets; branches must be relative, aligned, in-bounds, and not in delay slots; threaded shaders may not touch the upper half of registers; VPM DMA trigger writes are rejected.
- Dependencies/integration: relies heavily on `QPU_GET_FIELD` and VC4 QPU register enums from `vc4_qpu_defines.h`, allocates metadata arrays in `vc4_validated_shader_info`, and encodes texture/uniform relocation expectations consumed later by validation/submit code.
- Risks/study notes: this is a dataflow-lite validator, not full CFG analysis, so correctness depends on conservative resets at branch targets and thread switches; direct-TMU safety hinges on clamp tracking (`live_max_clamp_regs`/`live_min_clamp_offsets`), making that logic the highest-value area to study first.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_vec.c`
- Purpose: DRM encoder/connector driver for the VC4 SDTV VEC block, exposing PAL/NTSC-family composite output through atomic KMS.
- Important symbols: `struct vc4_vec`, `struct vc4_vec_variant`, `vc4_vec_tv_modes[]`, `vc4_vec_tv_mode_lookup()`, connector property handlers, and encoder hooks `vc4_vec_encoder_enable()`, `..._disable()`, `..._atomic_check()`.
- Configuration/modeling: large register define set maps VEC programming model; `vc4_vec_tv_modes[]` couples DRM TV modes plus `htotal` to hardware `CONFIG0/1` and optional custom subcarrier frequencies; legacy enum property maps old userspace values onto DRM TV mode state.
- Dependencies/integration: plugs into VC4 component framework, runtime PM, clocks, debugfs register dumps, and standard DRM helper layers (`connector_tv_check`, `drmm_encoder_init`, etc.); DT match selects DAC programming differences between BCM2835 and BCM2711.
- Risks/study notes: PAL vs PAL-60 is distinguished by `htotal`, so mode construction correctness matters; enable path mixes clock, PM, reset, and register sequencing, which is the likely failure surface for bring-up and suspend/resume issues.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/Kconfig`
- Purpose: defines `CONFIG_DRM_VERISILICON_DC`, the top-level build option for the Verisilicon DC-series DRM driver.
- Important configuration: depends on `DRM && COMMON_CLK` and `RISCV || COMPILE_TEST`; selects bridge connector, client selection, display/GEM DMA/KMS helpers, MMIO regmap, and videomode helpers.
- Integration role: this is the feature gate that pulls in the Verisilicon driver stack and its helper dependencies.
- Risks/study notes: dependency set implies a DMA-backed, bridge-oriented KMS driver; no optional subfeatures are exposed yet, so all runtime capability variation is handled in code rather than Kconfig.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/Makefile`
- Purpose: builds the Verisilicon DRM module object list.
- Important symbols: `verisilicon-dc-objs := vs_bridge.o vs_crtc.o vs_dc.o vs_drm.o vs_hwdb.o vs_plane.o vs_primary_plane.o`; final module is `verisilicon-dc.o`.
- Integration role: shows the driver is split into bridge, CRTC, core probe, DRM glue, hardware DB, format helpers, and primary plane code.
- Risks/study notes: no overlay/cursor modules are present in this subset; the visible stack appears intentionally minimal.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_bridge.c`
- Purpose: implements Verisilicon output bridge glue for two downstream interface types, DPI and DP, and programs output-side registers through regmap.
- Important symbols: `vsdc_dp_supported_fmts[]` maps Linux media-bus formats to hardware DP config encodings; `vs_bridge_enable_common()` programs polarity/enable/run bits; `vs_bridge_atomic_enable_dpi()` and `..._dp()` specialize per interface; `vs_bridge_init()` discovers downstream bridge topology and constructs encoder/bridge/connector objects.
- Dependencies/integration: uses OF graph (`of_graph_get_remote_node`, `devm_drm_of_get_bridge`), DRM bridge atomic bus-format negotiation, regmap writes into `vs_bridge_regs.h`, and ties each bridge to a `vs_crtc`.
- Risks/study notes: DPI output is currently hardcoded to RGB888 only; DP format validation is explicit and conservative. Interface detection assumes port numbering plus endpoint IDs match `VSDC_OUTPUT_INTERFACE_*`, so DT schema compatibility is critical.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_bridge.h`
- Purpose: public bridge definitions for the Verisilicon driver.
- Important symbols: `enum vs_bridge_output_interface`, `struct vs_bridge` holding DRM bridge/encoder/connector plus downstream bridge and owning `vs_crtc`, `drm_bridge_to_vs_bridge()`, and `vs_bridge_init()`.
- Integration role: shared contract between bridge implementation and DRM glue.
- Risks/study notes: thin header; object lifetime is managed by DRM managed allocators in the `.c` file, so callers should treat pointers as managed resources.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_bridge_regs.h`
- Purpose: register offsets and bitfield macros for Verisilicon bridge/panel/DP/DPI control.
- Important symbols: `VSDC_DISP_PANEL_CONFIG*`, `VSDC_DISP_DPI_CONFIG*`, `VSDC_DISP_DP_CONFIG*`, `VSDC_DISP_PANEL_START*`, and `VSDC_DISP_PANEL_CONFIG_EX_COMMIT`.
- Integration role: used by `vs_bridge.c` to translate DRM bus format/polarity state into hardware writes.
- Risks/study notes: macros encode raw shifts with little type safety; review `*_FMT_MASK` vs `*_FMT()` pairings when adding formats.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_crtc.c`
- Purpose: implements the CRTC half of the Verisilicon pipeline, including clock/vblank handling and programming display timing registers.
- Important symbols: `vs_crtc_atomic_enable()/disable()`, `vs_crtc_mode_set_nofb()`, `vs_crtc_mode_valid()`, `vs_crtc_mode_fixup()`, vblank hooks, and `vs_crtc_init()`.
- Dependencies/integration: uses per-output pixel clocks from `vs_dc`, regmap timing registers from `vs_crtc_regs.h`, DRM helper CRTC ops, and creates a primary plane via `vs_primary_plane_init()`.
- Risks/study notes: timing limits are bounded only by 15-bit register fields and clock roundability; negative sync polarity is applied by setting POL bits after a write, so mode-programming ordering deserves attention during debugging.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_crtc.h`
- Purpose: declares `struct vs_crtc` and CRTC init helpers.
- Important symbols: `VSDC_DISP_TIMING_VALUE_MAX`, `struct vs_crtc { drm_crtc base; struct vs_dc *dc; unsigned int id; }`, `drm_crtc_to_vs_crtc()`, `vs_crtc_init()`.
- Integration role: basic shared type used by bridge, DRM, and plane code.
- Risks/study notes: `id` is the hardware output index and is used directly in register macros; mismatched indexing would corrupt per-output routing.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_crtc_regs.h`
- Purpose: register definitions for display timing, dither, gamma, and display IRQ blocks.
- Important symbols: `VSDC_DISP_HSIZE/VSIZE/HSYNC/VSYNC` plus encoding macros, and IRQ-related `VSDC_DISP_IRQ_STA/EN`.
- Integration role: `vs_crtc.c` programs timing registers through these macros.
- Risks/study notes: the driver currently touches only a subset; dither/gamma definitions are present but unused in this subset.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_dc.c`
- Purpose: platform-driver entry point for the Verisilicon display controller core; owns MMIO, clocks, resets, IRQ, chip identity, and DRM initialization.
- Important symbols: `vs_dc_regmap_cfg`, `vs_dc_irq_handler()`, `vs_dc_probe()`, `vs_dc_remove()`, `vs_dc_shutdown()`, and `module_platform_driver`.
- Dependencies/integration: uses OF graph port count to size outputs, initializes regmap over MMIO, fills `vs_chip_identity` via `vs_fill_chip_identity()`, obtains `pix%u` clocks, then delegates DRM setup to `vs_drm_initialize()`.
- Risks/study notes: probe loops over `identity.display_count` when fetching pixel clocks, not `port_count`; if hardware exposes more displays than DT uses, missing clocks could still fail probe. IRQ path trusts `VSDC_TOP_IRQ_ACK` as readable pending bits and forwards raw mask to DRM code.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_dc.h`
- Purpose: core device state shared across Verisilicon submodules.
- Important symbols: `VSDC_MAX_OUTPUTS`, `VSDC_RESET_COUNT`, and `struct vs_dc` containing regmap, core/axi/ahb/pixel clocks, reset array, backpointer to DRM device, and chip identity.
- Integration role: central context passed into CRTC, plane, DRM, and probe logic.
- Risks/study notes: output count is statically capped at 2 in the software model.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_dc_top_regs.h`
- Purpose: top-level DC register definitions for reset, IRQ, and chip-identification registers.
- Important symbols: `VSDC_TOP_IRQ_ACK`, `VSDC_TOP_IRQ_EN`, `VSDC_TOP_IRQ_VSYNC(n)`, and chip ID registers `MODEL/REV/CUSTOMER_ID`.
- Integration role: used by probe, IRQ handling, and hardware identity detection.
- Risks/study notes: minimal header but ABI-relevant because identity matching depends entirely on these offsets.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_drm.c`
- Purpose: DRM device glue for the Verisilicon driver, wiring GEM DMA dumb buffers, mode config, KMS object creation, vblank, poll, registration, and shutdown.
- Important symbols: `vs_gem_dumb_create()` enforces 128-byte pitch alignment; `vs_drm_driver`; `vs_mode_config_init()`; `vs_drm_initialize()/finalize()/shutdown_handler()/handle_irq()`.
- Dependencies/integration: allocates `struct vs_drm_dev`, initializes one `vs_crtc` and one `vs_bridge` per hardware display, sets up DRM fbdev DMA helpers through driver macros, and dispatches VSYNC bits to `drm_crtc_handle_vblank()`.
- Risks/study notes: output slots are filled only when `vs_bridge_init()` succeeds; skipped outputs are tolerated. Driver max framebuffer size is fixed at 8192x8192 regardless of identity.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_drm.h`
- Purpose: declares the Verisilicon DRM-private wrapper around `struct drm_device`.
- Important symbols: `struct vs_drm_dev { struct drm_device base; struct vs_dc *dc; struct vs_crtc *crtcs[VSDC_MAX_OUTPUTS]; }` plus init/finalize/IRQ helpers.
- Integration role: shared state between core probe and submodules.
- Risks/study notes: header references `VSDC_MAX_OUTPUTS` from `vs_dc.h` indirectly through include order in users; consumers must include compatible headers.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_hwdb.c`
- Purpose: small hardware database mapping chip identity tuples to supported display count and framebuffer format tables.
- Important symbols: `vs_formats_array_no_yuv444`, `vs_formats_array_with_yuv444`, `vs_chip_identities[]`, and `vs_fill_chip_identity()`.
- Dependencies/integration: reads top-level chip registers through regmap and selects one of several hardcoded identity entries; the chosen `formats` list feeds plane initialization.
- Risks/study notes: the two visible format arrays are currently identical despite the names, so YUV444 capability differentiation is not implemented yet. Matching allows wildcard customer IDs via `~0U`, making entry order significant.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_hwdb.h`
- Purpose: declares hardware capability tables and chip-identity structure.
- Important symbols: `struct vs_formats`, `struct vs_chip_identity`, `vs_fill_chip_identity()`.
- Integration role: bridges low-level identity probing and format exposure to planes/DRM.
- Risks/study notes: `formats` is a pointer to static tables, so capability mutation at runtime is not expected.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_plane.c`
- Purpose: helper layer for format translation and framebuffer DMA-address calculation.
- Important symbols: `drm_format_to_vs_format()` maps DRM fourcc formats into hardware color/swizzle enums; `vs_fb_get_dma_addr()` derives scanout DMA address from GEM DMA object plus source rectangle.
- Dependencies/integration: used by primary plane programming; expects DMA-backed GEM objects and single-plane framebuffer layout.
- Risks/study notes: unsupported formats only emit `pr_warn()` and leave parts of `vs_format` potentially stale from caller perspective; correctness depends on callers only exposing formats from `vs_hwdb`. Address calculation assumes plane 0 only.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_plane.h`
- Purpose: public plane-format definitions and helper declarations.
- Important symbols: packed geometry macros `VSDC_MAKE_PLANE_SIZE/POS`, `enum vs_color_format`, `enum vs_swizzle`, `struct vs_format`, `drm_format_to_vs_format()`, `vs_fb_get_dma_addr()`, `vs_primary_plane_init()`.
- Integration role: shared by primary-plane code and helper logic.
- Risks/study notes: enum contains many YUV/indexed modes not yet wired up in `drm_format_to_vs_format()`.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_primary_plane.c`
- Purpose: implements the sole visible scanout plane for the Verisilicon driver.
- Important symbols: `vs_primary_plane_atomic_check()`, `..._atomic_enable()`, `..._atomic_disable()`, `..._atomic_update()`, and `vs_primary_plane_init()`.
- Dependencies/integration: uses `vs_plane` format helpers, regmap writes to `vs_primary_plane_regs.h`, and hooks into DRM atomic plane helper infrastructure.
- Integration behavior: update programs format/swizzle, DMA address, stride, destination rectangle, plane size, disables blending, then sets a commit bit; plane init exposes formats from `dc->identity.formats`.
- Risks/study notes: `vs_primary_plane_atomic_disable()` sets `VSDC_FB_CONFIG_EX_FB_EN` instead of clearing it, which looks suspicious in a disable path; if intentional, it is poorly named, and if not, it is a likely bug.

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_primary_plane_regs.h`
- Purpose: register offsets and bitfield macros for framebuffer/primary-plane control.
- Important symbols: `VSDC_FB_ADDRESS/STRIDE/CONFIG/SIZE/CONFIG_EX/TOP_LEFT/BOTTOM_RIGHT/BLEND_CONFIG` and associated masks/shifts.
- Integration role: consumed by `vs_primary_plane.c` for programming linear scanout.
- Risks/study notes: `VSDC_FB_CONFIG_TILE_MODE(v)` shifts by 14 while mask is `GENMASK(21, 17)`, which appears inconsistent and is worth verifying against hardware docs.

## `sources/bpf-next/drivers/gpu/drm/vgem/Kconfig`
- Purpose: defines `CONFIG_DRM_VGEM`, a virtual GEM-only DRM provider.
- Important configuration: depends on `DRM && MMU`, selects `DRM_GEM_SHMEM_HELPER`, module name `vgem`.
- Integration role: enables a render-node style software buffer-sharing device with no real display hardware.
- Risks/study notes: no KMS dependency, which matches its pure GEM/fencing role.

## `sources/bpf-next/drivers/gpu/drm/vgem/Makefile`
- Purpose: builds the `vgem` module from `vgem_drv.o` and `vgem_fence.o`.
- Integration role: cleanly separates core DRM registration from custom fence ioctl support.
- Risks/study notes: minimal object graph reflects the driver’s narrow scope.

## `sources/bpf-next/drivers/gpu/drm/vgem/vgem_drv.c`
- Purpose: implements the top-level vgem DRM device, file open/close handling, GEM object creation, fence ioctls, and module init/exit.
- Important symbols: singleton `vgem_device`, `vgem_open()/vgem_postclose()`, `vgem_ioctls[]`, `vgem_gem_create_object()`, `vgem_driver`, and module init/exit using `faux_device`.
- Dependencies/integration: uses `drm_gem_shmem_helper`; object creation forces `map_wc = true` because the driver lacks explicit CPU access ioctls and wants dma-buf sharing to remain coherent.
- Risks/study notes: module lifetime is singleton/global. Error unwinding is handled with devres groups on a synthetic device, so this is more like an infrastructure service than a normal bus-bound driver.

## `sources/bpf-next/drivers/gpu/drm/vgem/vgem_drv.h`
- Purpose: internal vgem declarations for per-file fence tracking and ioctl entry points.
- Important symbols: `struct vgem_file { idr fence_idr; mutex fence_mutex; }`, fence open/close helpers, and ioctl prototypes.
- Integration role: shared contract between core driver and fence implementation.
- Risks/study notes: fence IDs are per-file, not global.

## `sources/bpf-next/drivers/gpu/drm/vgem/vgem_fence.c`
- Purpose: implements vgem’s attachable software fences backed by `dma_fence`, timer expiry, and per-file IDR tracking.
- Important symbols: `struct vgem_fence`, `vgem_fence_create()`, `vgem_fence_attach_ioctl()`, `vgem_fence_signal_ioctl()`, `vgem_fence_open()/close()`, and 10-second `VGEM_FENCE_TIMEOUT`.
- Dependencies/integration: fences are attached to GEM reservation objects as read or write fences so exported dma-bufs expose synchronization to external consumers.
- Risks/study notes: attach ioctl rejects conflicting unsignaled fences via `dma_resv_test_signaled()`. Timeout auto-signals stalled fences, preventing indefinite hangs but making late user signaling return `-ETIMEDOUT`.

## `sources/bpf-next/drivers/gpu/drm/virtio/Kconfig`
- Purpose: build configuration for the virtio GPU DRM driver and its optional KMS support.
- Important configuration: `CONFIG_DRM_VIRTIO_GPU` depends on `DRM && VIRTIO_MENU && MMU`, selects GEM shmem, KMS helper, client selection, and shared-buffer support; `CONFIG_DRM_VIRTIO_GPU_KMS` gates modesetting and defaults to `y`.
- Integration role: separates render-only/headless deployments from scanout support.
- Risks/study notes: code in `virtgpu_kms.c` dynamically masks `DRIVER_MODESET/DRIVER_ATOMIC` when KMS is disabled.

## `sources/bpf-next/drivers/gpu/drm/virtio/Makefile`
- Purpose: object list for the virtio GPU driver.
- Important symbols: `virtio-gpu-y := ...` includes display, plane, GEM/object, fence, ioctl, prime, submit, trace, and queue logic.
- Integration role: indicates this subset covers most of the driver except some helper files not shown in prompt (`virtgpu_vq.c`, `virtgpu_vram.c`).
- Risks/study notes: ABI-sensitive command transport lives outside this subset, so this view is enough for interfaces and state flow, not full wire encoding.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_debugfs.c`
- Purpose: debugfs reporting for feature flags, fence progress, and host-visible memory allocator state.
- Important symbols: `virtio_gpu_features()`, `virtio_gpu_debugfs_irq_info()`, `virtio_gpu_debugfs_host_visible_mm()`, and `virtio_gpu_debugfs_init()`.
- Dependencies/integration: reads `struct virtio_gpu_device` feature booleans and `drm_mm`, and registers files through DRM debugfs.
- Risks/study notes: purely observational, but useful for validating negotiated features and fence advancement.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_display.c`
- Purpose: KMS scanout implementation for virtio-gpu, creating CRTCs/connectors/encoders/framebuffers and translating display-info/EDID into DRM modes.
- Important symbols: CRTC funcs/helpers, `virtio_gpu_framebuffer_init()`, `vgdev_output_init()`, `virtio_gpu_user_framebuffer_create()`, `virtio_gpu_modeset_init()/fini()`.
- Dependencies/integration: modesets are ultimately emitted through `virtio_gpu_cmd_set_scanout()`, planes come from `virtio_gpu_plane_init()`, and connector mode probing prefers EDID but falls back to display-info or default 1024x768.
- Risks/study notes: preferred-mode validation is loose by design, accepting exact default or near-host-reported size; actual modeset is deferred to plane update, so understanding `output->needs_modeset` is key.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_drv.c`
- Purpose: top-level virtio driver registration, probe/remove/shutdown, module parameter handling, and final `drm_driver` definition.
- Important symbols: module param `virtio_gpu_modeset`, `virtio_gpu_probe()`, `virtio_gpu_remove()`, `virtio_gpu_shutdown()`, `virtio_gpu_config_changed()`, `virtio_gpu_driver`, and final static `drm_driver driver`.
- Dependencies/integration: probe allocates DRM device on the parent device, applies PCI VGA aperture quirks when relevant, calls `virtio_gpu_init()`, registers DRM, and enables DRM client setup.
- Risks/study notes: firmware-only environments can suppress probe unless modeset is explicitly enabled; shutdown only unplugs DRM, while full teardown happens in remove.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_drv.h`
- Purpose: central private header for virtio-gpu, defining nearly all internal driver state and cross-file APIs.
- Important symbols: object/resource structs, fence structs, `virtio_gpu_output`, framebuffer/plane private states, virtqueue wrapper, capability-cache types, `struct virtio_gpu_device`, and `struct virtio_gpu_fpriv`.
- Dependencies/integration: all major subsystems share this header; it encodes the internal ABI between KMS, GEM, virtqueue, fencing, prime, and submit code.
- Risks/study notes: many fields are concurrency-sensitive (`display_info_lock`, `resource_export_lock`, `host_visible_lock`, work items, waitqueues). This is the best map of subsystem boundaries.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_fence.c`
- Purpose: driver-private GPU fence implementation that tracks virtio completion IDs and signals `dma_fence`s when host responses arrive.
- Important symbols: `virtio_gpu_fence_alloc()`, `virtio_gpu_fence_emit()`, `virtio_gpu_fence_event_process()`, and `virtio_gpu_fence_ops`.
- Dependencies/integration: emitted fences annotate outgoing virtio commands; completion path walks `fence_drv.fences`, signals same-context earlier fences first, and optionally sends DRM events.
- Risks/study notes: `signaled()` always returns false and only warns about pre-emit use, so fences must not escape before `virtio_gpu_fence_emit()`. Matching is by exact `fence_id`, then same-context ordering.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_gem.c`
- Purpose: GEM object creation/open/close paths and the helper type `virtio_gpu_object_array` used for batched reservation/fence handling.
- Important symbols: `virtio_gpu_mode_dumb_create()`, `virtio_gpu_gem_object_open()/close()`, `virtio_gpu_array_*()` helpers, and `virtio_gpu_array_put_free_work()`.
- Dependencies/integration: object creation delegates to `virtio_gpu_object_create()`; open/close attach/detach resources to virgl contexts; array helpers are reused by submit, transfer, and flush paths for reservation locking and fence injection.
- Risks/study notes: dumb buffers are forced to 32 bpp and page-aligned. Array cleanup is delayed via workqueue in some paths, so ownership transfer must be followed carefully.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_ioctl.c`
- Purpose: implements userspace ioctls for mapping, feature queries, resource creation/info, data transfer, waits, caps, blob creation, and context initialization.
- Important symbols: `virtio_gpu_getparam_ioctl()`, `virtio_gpu_resource_create_ioctl()`, `virtio_gpu_transfer_*_ioctl()`, `virtio_gpu_wait_ioctl()`, `virtio_gpu_get_caps_ioctl()`, `virtio_gpu_resource_create_blob_ioctl()`, `virtio_gpu_context_init_ioctl()`, and `virtio_gpu_ioctls[]`.
- Dependencies/integration: heavily uses `virtio_gpu_fpriv`, object arrays, private fences, capability cache, and virgl context creation; many ioctls conditionally require `has_virgl_3d`, `has_resource_blob`, or `has_context_init`.
- Risks/study notes: blob validation is strict on memory type, UUID capability, and dword alignment of host3D command streams. `getparam` copies `int` values to a user `u64` pointer, which is intentional ABI behavior but worth remembering.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_kms.c`
- Purpose: common device initialization/teardown and virtqueue/KMS feature negotiation for virtio-gpu.
- Important symbols: `virtio_gpu_config_changed_work_func()`, `virtio_gpu_init_vq()`, `virtio_gpu_get_capsets()`, `virtio_gpu_init()`, `virtio_gpu_deinit()`, `virtio_gpu_release()`, `virtio_gpu_driver_open()/postclose()`.
- Dependencies/integration: negotiates virtio feature bits, sets up queues/work items/IDAs/waitqueues, initializes modeset through `virtio_gpu_modeset_init()`, fetches EDID/display info/capsets, and manages per-file virgl contexts.
- Risks/study notes: host-visible shared-memory support is optional and uses `drm_mm`; cleanup is split between `deinit()` and `release()`. KMS can be compiled in yet runtime-disabled by config or zero scanouts.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_object.c`
- Purpose: low-level object lifetime management, resource ID allocation, GEM object creation, shmem-to-virtio attachment, and host resource destruction.
- Important symbols: `virtio_gpu_resource_id_get()/put()`, `virtio_gpu_cleanup_object()`, `virtio_gpu_detach_object_fenced()`, `virtio_gpu_create_object()`, `virtio_gpu_object_create()`.
- Dependencies/integration: combines DRM shmem objects with virtio resource creation/attach commands; optional virglrenderer workaround avoids resource ID reuse by using a global monotonic sequence instead of an IDA.
- Risks/study notes: cleanup for created objects is asynchronous because resource unref completion owns final free. Imported/VRAM objects have separate destroy paths and lock requirements.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_plane.c`
- Purpose: plane implementation for primary and cursor scanout, including damage-based flushes, imported-buffer handling, panic path support, and scanout updates.
- Important symbols: `virtio_gpu_translate_format()`, plane state duplication, `virtio_gpu_primary_plane_update()`, `virtio_gpu_cursor_plane_update()`, `virtio_gpu_plane_prepare_fb()/cleanup_fb()`, panic helpers, and `virtio_gpu_plane_init()`.
- Dependencies/integration: updates dumb buffers via transfer-to-host commands, then flushes host resources; modeset requests from CRTC are consumed here via `output->needs_modeset`; imported dma-bufs are dynamically attached and mapped into guest resources.
- Risks/study notes: fencing behavior differs for dumb, guest blob, and imported buffers. `virtio_gpu_resource_flush()` may wait briefly on a fence after notify, so latency/debugging should focus there when display updates stall.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_prime.c`
- Purpose: dma-buf export/import support, including virtio-specific UUID exposure and imported-buffer reification as guest blob resources when supported.
- Important symbols: `virtgpu_dmabuf_ops`, `virtio_gpu_resource_assign_uuid()`, `virtgpu_gem_prime_export()`, `virtgpu_dma_buf_import_sgt()`, `virtgpu_gem_prime_import()`.
- Dependencies/integration: exports use `virtio_dma_buf_export`; imports attach to foreign dma-bufs, pin/map SG tables, and create guest blob resources backed by imported memory.
- Risks/study notes: cross-device blob export requires UUID support and correct blob flags. Import path reuses `buf->resv` directly and depends on attachment move notifications to detach/unmap safely.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_submit.c`
- Purpose: virgl execbuffer submission path with explicit fence-fd handling, syncobj dependencies, ring selection, and post-submit syncobj signaling.
- Important symbols: `struct virtio_gpu_submit`, `virtio_gpu_parse_deps()`, `virtio_gpu_parse_post_deps()`, `virtio_gpu_fence_event_create()`, `virtio_gpu_init_submit()`, `virtio_gpu_execbuffer_ioctl()`.
- Dependencies/integration: consumes `virtio_gpu_fpriv` ring/context state, waits on incoming fences unless same-context, locks GEM reservations, submits via `virtio_gpu_cmd_submit()`, and exports completion through sync file, syncobjs, or DRM event.
- Risks/study notes: this is the densest userspace ABI path in the subset. Ordering is deliberate: parse deps, wait on external fences, lock buflist, submit, then install out-fence/syncobj state. Ring-context filtering avoids self-deadlock on same-context dependencies.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_trace.h`
- Purpose: tracepoint definitions for queued and responded virtio-gpu control commands.
- Important symbols: event class `virtio_gpu_cmd` and events `virtio_gpu_cmd_queue` / `virtio_gpu_cmd_response`.
- Dependencies/integration: records virtqueue metadata, command header fields, fence/context IDs, and queue free space; included by transport code via generated tracepoints.
- Risks/study notes: trace ABI is stable enough for debugging but derived directly from internal command headers, so field meaning follows virtio-gpu protocol.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_trace_points.c`
- Purpose: instantiates the tracepoints declared in `virtgpu_trace.h`.
- Important symbols: `#define CREATE_TRACE_POINTS` and inclusion of `virtgpu_trace.h`.
- Integration role: required compilation unit for trace event generation.
- Risks/study notes: no logic; purely build/link support for instrumentation.
