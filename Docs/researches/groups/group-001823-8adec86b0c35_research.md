## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_vq.c`
- Purpose: central virtio-gpu command transport layer. It allocates `virtio_gpu_vbuffer`s, marshals control/cursor commands into scatterlists, submits them to virtqueues, reclaims responses, and dispatches higher-level resource/context/display/capability operations.
- Important symbols: `virtio_gpu_get_vbuf()`/`free_vbuf()` manage inline-vs-external response storage; `virtio_gpu_queue_ctrl_sgs()` and `virtio_gpu_queue_fenced_ctrl_buffer()` handle queue capacity, fence emission, reservation unlocks, and `pending_commands`; `virtio_gpu_dequeue_ctrl_func()`/`virtio_gpu_dequeue_cursor_func()` reclaim completions and invoke `resp_cb`.
- Dependencies: heavy use of virtio (`virtqueue_*`, `virtio_has_dma_quirk`), DRM core (`drm_dev_enter`, hotplug helpers, EDID helpers), DMA sync for shmem BOs, and virtgpu-private helpers such as fence processing, object-array locking, UUID import, and tracing.
- Integration role: this is the boundary between DRM/virtgpu object management and the virtio GPU device ABI. Nearly every visible command helper (`*_resource_*`, `*_transfer_*`, `*_context_*`, `*_capset_*`, `*_map*`, `*_scanout*`) ultimately packages a specific virtio command header and submits it through this file.
- Risks: many paths rely on `BUG_ON`/`WARN_ON`; queue wait loops block on `ack_queue`; panic paths use reduced checks and `GFP_ATOMIC`; response callbacks update shared driver state under multiple locks (`display_info_lock`, `resource_export_lock`, `host_visible_lock`), so sequencing matters.
- Study notes: command helpers mostly follow the same pattern: allocate vbuf, zero command, fill little-endian fields, attach `objs`/extra payload, then queue fenced or unfenced. The callback-based commands are the ones that mutate cached capability, EDID, UUID, and mapping state asynchronously.

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_vram.c`
- Purpose: GEM/VRAM object support for host-visible virtio-gpu blob resources, including mmap and dma-buf export plumbing.
- Important symbols: `virtio_gpu_vram_free()` asynchronously unmaps/unrefs created resources; `virtio_gpu_vram_mmap()` validates mappable blobs, waits for `map_state`, selects cache attributes from `map_info`, and remaps host-visible PFNs; `virtio_gpu_vram_map()` allocates a `drm_mm` node and issues `virtio_gpu_cmd_map()`.
- Dependencies: DRM GEM object hooks, `drm_mm`, `io_remap_pfn_range`, DMA resource mapping, `virtio_gpu_cmd_*` operations from `virtgpu_vq.c`, and blob flags like `VIRTGPU_BLOB_FLAG_USE_MAPPABLE`.
- Integration role: this file connects blob resource creation to Linux memory mappings. `virtio_gpu_vram_create()` creates the blob resource, reserves host-visible aperture space when needed, and returns a GEM object using `virtio_gpu_vram_funcs`.
- Risks: cleanup is deferred and command-driven, so failures can leave state transitions asynchronous; `virtio_gpu_vram_map_dma_buf()` returns an empty stub `sg_table` for non-mappable virtio consumers, which is subtle but intentional ABI behavior.
- Study notes: the mmap path only works after an async map reply has moved `map_state` out of `STATE_INITIALIZING`; the dma-buf export path distinguishes host-visible mappings from UUID-based access.

## `sources/bpf-next/drivers/gpu/drm/vkms/Kconfig`
- Purpose: build-time configuration for VKMS and its KUnit tests.
- Important configuration: `DRM_VKMS` depends on `DRM && MMU`, selects KMS helpers, shmem GEM helper, `CONFIGFS_FS`, and `CRC32`; `DRM_VKMS_KUNIT_TEST` depends on both `DRM_VKMS` and `KUNIT`.
- Integration role: enables the virtual DRM driver itself and optionally compiles its unit tests.
- Risks: the help text marks VKMS experimental; enabling KUnit tests is explicitly developer-focused and not distribution-oriented.
- Study notes: `CONFIGFS_FS` is selected because this subset includes a configfs-driven runtime configuration interface.

## `sources/bpf-next/drivers/gpu/drm/vkms/Makefile`
- Purpose: object list for the VKMS driver.
- Important symbols/configuration: `vkms-y` aggregates core runtime pieces including driver, planes, output, formats, composer, config, configfs, colorops, LUTs, and writeback.
- Integration role: binds `CONFIG_DRM_VKMS` to `vkms.o` and routes `CONFIG_DRM_VKMS_KUNIT_TEST` into the `tests/` subdirectory.
- Study notes: the object list is a useful subsystem map; in this subset, `vkms_config*`, `vkms_composer*`, `vkms_formats*`, and `vkms_colorop.c` are central logic units.

## `sources/bpf-next/drivers/gpu/drm/vkms/tests/Makefile`
- Purpose: KUnit test aggregation for VKMS.
- Important configuration: builds `vkms_config_test.o`, `vkms_format_test.o`, and `vkms_color_test.o` into `vkms-kunit-tests.o`.
- Integration role: keeps test compilation separate behind `CONFIG_DRM_VKMS_KUNIT_TEST`.
- Study notes: test coverage in this subset targets config graph validation, LUT/matrix/color helpers, and YUV-to-ARGB conversion correctness.

## `sources/bpf-next/drivers/gpu/drm/vkms/tests/vkms_color_test.c`
- Purpose: KUnit coverage for color helper math exported from the composer/LUT path.
- Important symbols: validates `get_lut_index()`, `lerp_u16()`, `apply_lut_to_channel_value()`, `apply_3x4_matrix()`, and predefined LUTs such as `linear_eotf`, `srgb_eotf`, and `srgb_inv_eotf`.
- Dependencies: `vkms_composer.h`, `vkms_luts.h`, DRM fixed-point helpers, and `EXPORTED_FOR_KUNIT_TESTING` namespace exports.
- Integration role: locks in fixed-point interpolation, LUT lookup, and CTM behavior that production composition depends on.
- Risks: tests tolerate approximate behavior in some paths rather than exact equality, reflecting quantization/rounding realities; BT.709 expectations are range-based rather than exact constants.
- Study notes: the lerp table is especially useful for understanding rounding boundaries at `0x80000000` and `0x100000000` fixed-point positions.

## `sources/bpf-next/drivers/gpu/drm/vkms/tests/vkms_config_test.c`
- Purpose: exhaustive KUnit validation of the in-memory VKMS configuration model.
- Important symbols: exercises constructors/destructors, `vkms_config_default_create()`, validity rules, attach/detach semantics for plane/CRTC/encoder/connector relationships, and connector status setters/getters.
- Dependencies: `vkms_config.h` iteration macros and exported config helpers.
- Integration role: documents the expected graph invariants enforced by `vkms_config_is_valid()`: bounded counts, one primary per CRTC, at most one cursor per CRTC, non-empty possible-CRTC/encoder sets, and cross-config attach rejection.
- Risks: the tests intentionally mutate configs into invalid states, so they reveal API contracts but not concurrency behavior.
- Study notes: this file is the best compact spec for the config subsystem’s rules and edge cases.

## `sources/bpf-next/drivers/gpu/drm/vkms/tests/vkms_format_test.c`
- Purpose: KUnit verification of YUV-to-ARGB conversion for multiple encodings and ranges.
- Important symbols: parameterized `yuv_u16_to_argb_u16_cases`, `get_conversion_matrix_to_argb_u16()`, and `argb_u16_from_yuv161616()`.
- Dependencies: `vkms_formats.h`, DRM encoding/range enums, and internal DRM helpers for test descriptions.
- Integration role: validates the fixed-point conversion matrices used by plane readers for semiplanar/planar YUV formats.
- Risks: conversions are checked with tolerated per-channel error (`<= 0x1ff`), acknowledging non-reversible color transforms and fixed-point loss.
- Study notes: the embedded comments record how reference values were generated externally, which is useful when reconciling matrix constants in `vkms_formats.c`.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_colorop.c`
- Purpose: constructs a default per-plane DRM color pipeline for VKMS.
- Important symbols: `supported_tfs` restricts 1D curve ops to sRGB EOTF and inverse EOTF; `vkms_initialize_color_pipeline()` builds a four-op chain: 1D curve -> CTM 3x4 -> CTM 3x4 -> 1D curve; `vkms_initialize_colorops()` exposes that chain through the plane `COLOR_PIPELINE` property.
- Dependencies: DRM colorop APIs (`drm_plane_colorop_*_init`, `drm_colorop_set_next_property`), plane/property infrastructure, and `kzalloc_obj`.
- Integration role: complements `vkms_composer.c`, whose `pre_blend_color_transform()` walks `plane_state->base.base.color_pipeline` and executes matching operations in software.
- Risks: cleanup only frees ops created before failure; the pipeline depth is hardcoded (`MAX_COLOR_PIPELINE_OPS 4`) and the property name is dynamically allocated.
- Study notes: this file defines the runtime topology of plane color transforms; the actual math lives in the composer.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_composer.c`
- Purpose: software compositor for VKMS. It blends active planes line-by-line, applies plane color pipelines and CRTC gamma LUT, computes CRCs, and optionally writes back composed output.
- Important symbols: `lerp_u16()`, `get_lut_index()`, `apply_lut_to_channel_value()`, and `apply_3x4_matrix()` are KUnit-visible math primitives; `blend_line()` handles src/dst rect mapping plus rotation; `compose_active_planes()` allocates scanline buffers; `vkms_composer_worker()` performs frame composition and CRC/writeback completion.
- Dependencies: DRM atomic helpers, blending/colorop APIs, CRC32, fixed-point math, writeback helpers, LUT definitions from `vkms_luts.h`, and `vkms_plane_state` callbacks supplied by format code.
- Integration role: this is the core renderer behind VKMS CRC capture and writeback. `vkms_crtc.c` schedules `composer_work`, and plane/readback format handlers plug in through function pointers.
- Risks: correctness depends on several invariants checked only with `WARN_ON`; color pipelines may intentionally produce temporarily out-of-range signed values before final clamp; line-buffer allocation failure drops composition for the frame.
- Study notes: the key execution order is background fill -> per-plane read/transform/blend -> CRTC gamma LUT -> CRC/writeback. Rotation handling is done by inverse-transforming destination scanlines back into source coordinates.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_composer.h`
- Purpose: small public header for composer-visible color helpers and LUT channel indexing.
- Important symbols: `enum lut_channel` must match `struct drm_color_lut` field order; KUnit-only declarations expose `lerp_u16`, LUT lookup/application, and CTM application.
- Integration role: shared between production composer code and tests.
- Risks: the comment explicitly ties enum ordering to external struct layout, so silent reordering would corrupt channel access.
- Study notes: most compositor internals stay private; only mathematically testable helpers are surfaced here.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_config.c`
- Purpose: implementation of the runtime VKMS topology/configuration model and its validation/debugfs exposure.
- Important symbols: `vkms_config_create()`/`destroy()`, `vkms_config_default_create()`, `vkms_config_is_valid()`, and create/destroy/attach/detach helpers for planes, CRTCs, encoders, and connectors. Relationship sets are stored in `xarray`s.
- Dependencies: list APIs, xarray, DRM debugfs/printing, and `vkms_device` linkage via `config->dev`.
- Integration role: serves both static default-device creation (`vkms_drv.c`) and dynamic configfs-driven device assembly (`vkms_configfs.c`); validity checks gate whether a config can instantiate a VKMS device.
- Risks: `vkms_config_default_create()` collapses all failures into `ERR_PTR(-ENOMEM)` even when an attach helper failed for another reason; validation limits are strict (`1..31` objects of each kind).
- Study notes: validation is intentionally structural, not behavioral. The `*_destroy_*` helpers also scrub reverse links by detaching dependent relationships before freeing nodes.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_config.h`
- Purpose: type definitions, iteration macros, inline accessors, and public API for VKMS configuration objects.
- Important symbols: `struct vkms_config` plus per-node structs for plane/CRTC/encoder/connector; `vkms_config_*_for_each_*` macros; inline setters/getters for plane type, default pipeline, CRTC writeback, and connector status.
- Dependencies: Linux lists/xarray, DRM connector status enums, and `vkms_drv.h` types for temporary back-pointers.
- Integration role: this header is the contract used by driver init, configfs, tests, and connector/device creation paths.
- Risks: comments note several embedded pointers are “internal usage” only and not lifetime-managed by the config object.
- Study notes: the xarray-backed “possible” sets model graph edges, while list heads model object ownership/order.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_configfs.c`
- Purpose: configfs frontend for creating, editing, linking, enabling, and destroying VKMS device configurations at runtime.
- Important symbols: per-object wrappers (`vkms_configfs_device`, `_plane`, `_crtc`, `_encoder`, `_connector`); `device_enabled_store()` creates/destroys a real VKMS device from a validated config; link handlers map configfs symlinks onto attach/detach APIs.
- Dependencies: configfs, mutexes with `scoped_guard`, the config subsystem, and driver entry points `vkms_create()`/`vkms_destroy()` plus connector hotplug trigger.
- Integration role: turns the abstract config graph into a userspace-manipulable tree under `/config/vkms`, with default child groups for planes/CRTCs/encoders/connectors and nested “possible_*” groups for relationship links.
- Risks: almost all mutation is blocked once `enabled` is true, but connector status changes are allowed live and trigger hotplug; object release paths depend on configfs lifetime callbacks and the device lock for consistency.
- Study notes: this file is mostly impedance-matching between configfs object model and `vkms_config.c` APIs. The special-case rejection of `DEFAULT_DEVICE_NAME` avoids clashing with the module-created default device.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_configfs.h`
- Purpose: tiny interface for configfs subsystem registration.
- Important symbols: `vkms_configfs_register()` and `vkms_configfs_unregister()`.
- Integration role: called from module init/exit in `vkms_drv.c`.
- Study notes: all implementation detail stays in `vkms_configfs.c`; this header is only lifecycle plumbing.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_connector.c`
- Purpose: DRM connector implementation for VKMS.
- Important symbols: `vkms_connector_detect()` reads status from the current config object when still present; `vkms_conn_get_modes()` synthesizes standard no-EDID modes and marks the default preferred mode; `vkms_trigger_connector_hotplug()` emits a helper hotplug event.
- Dependencies: DRM connector/atomic/probe helpers, config iteration, and `vkms_connector` wrapper type.
- Integration role: bridges `vkms_config_connector.status` into the live DRM connector state and provides hotplug behavior for configfs status changes.
- Risks: detection intentionally falls back to the connector’s current status if the backing config object was deleted, so runtime state can outlive config nodes.
- Study notes: mode enumeration is synthetic only in this visible code; there is no EDID generation path here.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_connector.h`
- Purpose: connector wrapper definition and public helper declarations.
- Important symbols: `struct vkms_connector`, `drm_connector_to_vkms_connector`, `vkms_connector_init()`, and `vkms_trigger_connector_hotplug()`.
- Integration role: keeps VKMS-specific connector type separate from generic DRM connector APIs.
- Study notes: the wrapper is minimal; most behavior is implemented by DRM helper callbacks in `vkms_connector.c`.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_crtc.c`
- Purpose: DRM CRTC implementation for VKMS, including vblank-driven composer scheduling and atomic state management.
- Important symbols: `vkms_crtc_handle_vblank_timeout()` queues `composer_work` and tracks frame ranges for CRC catch-up; `vkms_atomic_crtc_duplicate_state()`/`destroy_state()`/`reset()` manage `vkms_crtc_state`; `vkms_crtc_atomic_check()` builds the `active_planes` z-ordered list; `vkms_crtc_init()` wires helpers, gamma size, color management, background color property, and ordered workqueue.
- Dependencies: DRM atomic/vblank helpers, DMA-fence signalling helpers, and composer entry points from `vkms_composer.c`.
- Integration role: this file feeds compositor inputs. It snapshots visible planes into driver state during atomic check and hands the current state to the worker during flush/vblank.
- Risks: `vkms_atomic_crtc_reset()` calls `__drm_atomic_helper_crtc_reset()` before checking allocation success; `active_planes` allocation is one-shot per state and depends on affected-plane enumeration being correct.
- Study notes: CRC generation is decoupled from vblank timing by workqueue execution, with `frame_start`/`frame_end` used to backfill missed frames when composition lags.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_drv.c`
- Purpose: VKMS module entry point and top-level DRM device lifecycle.
- Important symbols: module params `enable_cursor`, `enable_writeback`, `enable_overlay`, `enable_plane_pipeline`, `create_default_dev`; `vkms_create()` instantiates a faux-backed DRM device from a `vkms_config`; `vkms_destroy()` tears it down; `vkms_atomic_commit_tail()` flushes composer work after atomic commits.
- Dependencies: faux device support, DRM GEM/shmem/fbdev helpers, mode config, vblank, configfs registration, and `vkms_output_init()` from outside this subset.
- Integration role: ties together config, mode-setting init, debugfs, driver registration, and optional automatic creation of a default VKMS device at module load.
- Risks: `vkms_atomic_check()` divides by `sizeof(struct drm_color_lut *)`, which is visibly suspicious for a LUT byte-length check; configfs is registered before default-device creation, so init failures after that point rely on module-exit cleanup paths.
- Study notes: `vkms_create()` stores the created `vkms_device` back into `config->dev`, making the config object both a construction spec and a handle for later destruction.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_drv.h`
- Purpose: central VKMS internal header with shared data structures, helper prototypes, and constants.
- Important symbols: display bounds/constants, `vkms_frame_info`, internal pixel structs, `pixel_read_line_t`/`pixel_write_t`, `conversion_matrix`, `vkms_plane_state`, `vkms_color_lut`, `vkms_crtc_state`, `vkms_output`, and `vkms_device`.
- Dependencies: DRM core/framebuffer/GEM/writeback APIs and Linux hrtimer support.
- Integration role: defines the interfaces between plane format readers, compositor, writeback, config system, and device init.
- Risks: several structs mix ownership/state from multiple subsystems; comments are important for lifetime and precision assumptions, especially `pixel_argb_u16` machine-endian layout and `active_planes` z-order.
- Study notes: this header is the best map of VKMS runtime architecture in this subset.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_formats.c`
- Purpose: pixel format conversion backend for VKMS planes and writeback.
- Important symbols: address/stride helpers (`packed_pixels_*`, `get_block_step_bytes`, subsampling helpers); format-specific `*_read_line` functions generated by macros; `argb_u16_from_yuv161616()`; writeback converters like `argb_u16_to_ARGB8888`; dispatchers `get_pixel_read_line_function()` and `get_pixel_write_function()`; YUV conversion matrix selection in `get_conversion_matrix_to_argb_u16()`.
- Dependencies: DRM format metadata (`drm_format_info_*`), fixed-point math, framebuffer pitches/offsets, and `vkms_plane_state.conversion_matrix`.
- Integration role: supplies the per-plane scanline reader callbacks consumed by the composer and the per-pixel writer used by writeback. It is the format/ABI translation layer for VKMS software rendering.
- Risks: unsupported formats hit `BUG()` rather than graceful failure, assuming atomic checks already filtered them; many helpers assume block geometry constraints and warn if misused; YUV subsampling math is subtle and direction-dependent.
- Study notes: the macro-generated read paths exist for performance; the comments explicitly say factoring out the inner loop caused major slowdown. The matrix tables in this file are the production values validated by `vkms_format_test.c`.

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_formats.h`
- Purpose: public interface for VKMS format conversion helpers.
- Important symbols: `get_pixel_read_line_function()`, `get_pixel_write_function()`, `get_conversion_matrix_to_argb_u16()`, and KUnit-visible `argb_u16_from_yuv161616()`.
- Integration role: imported by plane setup, composer tests, and any writeback path needing conversion callbacks.
- Study notes: this header exposes the dispatch layer, not the per-format implementations; unsupported-format behavior is intentionally delegated to the `.c` file.
