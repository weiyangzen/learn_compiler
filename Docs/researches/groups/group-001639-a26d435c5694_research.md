## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_crtc.c`
- Generic Exynos CRTC glue layer: wires `drm_crtc_funcs`/`drm_crtc_helper_funcs` to per-controller callbacks in `struct exynos_drm_crtc_ops`, manages atomic enable/disable/check/begin/flush, vblank hooks, and type-based lookup for encoder routing.
- Key symbols are `exynos_drm_crtc_create()`, `exynos_drm_crtc_get_by_type()`, `exynos_drm_set_possible_crtcs()`, `exynos_crtc_handle_event()`, and `exynos_drm_crtc_te_handler()`; integration depends on `to_exynos_crtc()` and backend-specific `ops` supplied by controllers like FIMD.
- Risks/study notes: disable path manually sends pending vblank events only when `!crtc->state->active`; `exynos_crtc_handle_event()` assumes `drm_crtc_vblank_get()` succeeds and warns otherwise; on CRTC init failure it explicitly destroys the primary plane, so follow ownership expectations in plane creation code.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_crtc.h`
- Public CRTC-facing header for the Exynos DRM subset: exposes creation, lookup, possible-CRTC assignment, TE handling, and page-flip event handoff.
- It depends on shared types from `exynos_drm_drv.h`, especially `struct exynos_drm_crtc`, `enum exynos_drm_output_type`, and the callback contract implemented by display-controller backends.
- Study notes: this file is intentionally thin; most semantics live in `exynos_drm_drv.h` for types and `exynos_drm_crtc.c` for lifecycle/event behavior.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_dma.c`
- Central DMA/IOMMU registration helper for Exynos DRM subdrivers: establishes shared DMA mapping state in `struct exynos_drm_private`, attaches/detaches component devices, and tears mappings down at driver shutdown.
- Important configuration branches are `CONFIG_EXYNOS_IOMMU`, `CONFIG_ARM_DMA_USE_IOMMU`, and `CONFIG_IOMMU_DMA`; `priv->dma_dev` becomes the canonical DMA device, while `priv->mapping` stores either an ARM DMA-IOMMU mapping or an IOMMU domain.
- Risks/study notes: behavior collapses to no-op stubs when configs are absent; attach requires identical DMA ops between master and subdevice; `exynos_drm_cleanup_dma()` always calls `arm_iommu_release_mapping()` behind the `CONFIG_EXYNOS_IOMMU` guard, so read it together with the compile-time stubs.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_dpi.c`
- Simple parallel-output encoder/connector driver: discovers either fixed DT timings or a remote `drm_panel`, exposes a `DRM_MODE_CONNECTOR_DPI` connector, and powers the panel on/off in encoder enable/disable hooks.
- Key pieces are `struct exynos_dpi`, `exynos_dpi_parse_dt()`, `exynos_dpi_get_modes()`, `exynos_dpi_bind()`, and the DT port constants with `FIMD_PORT_RGB`; `display-timings` override panel-reported modes.
- Risks/study notes: `mode_set` is intentionally empty, so programming is expected elsewhere; `exynos_dpi_probe()` returns `NULL` on DT-parse failure rather than an error pointer; connector polling is set to `DRM_CONNECTOR_POLL_HPD` even though detect always returns connected.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_drv.c`
- Top-level Exynos DRM driver: defines the `drm_driver`, per-file open/close behavior, Exynos-specific IOCTL table, component-master bind/unbind, PM hooks, and registration order for all Exynos display/IPP/G2D platform drivers and virtual devices.
- Important symbols/config are `exynos_drm_driver`, `exynos_drm_drivers[]`, `DRM_COMPONENT_DRIVER`/`DRM_VIRTUAL_DEVICE`/`DRM_FIMC_DEVICE`, `exynos_drm_bind()`, and `exynos_drm_match_add()`; integration spans GEM, fbdev emulation, G2D, IPP, VIDI, and all component subdrivers.
- Risks/study notes: possible-clone setup runs before `component_bind_all()`, so only already-present encoders are included; component matching relies on platform driver discovery order; follow the unwind labels in `exynos_drm_bind()` to understand ownership of DMA mappings, mode_config, and `dev_private`.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_drv.h`
- Shared internal header for Exynos DRM core types: defines output types, plane state/config/capabilities, CRTC callback ABI, private per-file/per-device data, and compile-time stubs for optional modules like DPI and FIMC checks.
- Core symbols are `enum exynos_drm_output_type`, `struct exynos_drm_plane_state`, `struct exynos_drm_plane`, `struct exynos_drm_crtc_ops`, `struct exynos_drm_crtc`, `struct exynos_drm_private`, and helpers like `to_exynos_crtc()` and `is_drm_iommu_supported()`.
- Study notes: this is the main integration contract for the subset; backends populate `ctx`, optional `pipe_clk`, and CRTC ops, while other modules consume `MAX_FB_BUFFER`, DMA helpers, and the exported platform-driver externs.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_dsi.c`
- Exynos glue around the generic Samsung DSIM block: creates a DRM encoder, registers/unregisters the MIPI DSI host through the component framework, forwards TE IRQs to the attached Exynos CRTC, and updates LCD command/video mode state.
- Key symbols are `struct exynos_dsi`, `exynos_dsi_te_irq_handler()`, `exynos_dsi_host_attach()`, `exynos_dsi_bind()`, and the `exynos_dsi_of_match[]` table that selects `samsung_dsim_plat_data` variants per SoC.
- Risks/study notes: `drm_bridge_attach()` return value is ignored; `exynos_dsi_host_attach()` dereferences `exynos_drm_crtc_get_by_type(...)->i80_mode` without checking `IS_ERR`; read this file with `exynos_drm_crtc_te_handler()` and DSIM core behavior to understand command-mode page-flip timing.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fb.c`
- Framebuffer and mode-config setup for Exynos DRM: validates framebuffer GEM backing, creates DRM framebuffer objects from GEM planes, exposes DMA-address lookup for scanout code, and installs atomic mode-config callbacks.
- Important symbols are `check_fb_gem_memory_type()`, `exynos_drm_framebuffer_init()`, `exynos_user_fb_create()`, `exynos_drm_fb_dma_addr()`, and `exynos_drm_mode_config_init()`; framebuffer creation depends on `exynos_drm_gem_get()` and `drm_helper_mode_fill_fb_struct()`.
- Risks/study notes: noncontiguous GEM buffers are rejected only when no IOMMU mapping exists; user-FB size checks are per-plane and based on `height * pitch + offset`; study this together with `exynos_drm_gem.c` and scanout drivers that consume `exynos_drm_fb_dma_addr()`.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fb.h`
- Minimal framebuffer header exporting Exynos framebuffer creation, DMA-address retrieval, and mode-config initialization.
- It depends directly on `exynos_drm_gem.h`, reflecting that Exynos framebuffers are built around Exynos GEM objects rather than custom framebuffer subclasses.
- Study notes: all interesting policy is in `exynos_drm_fb.c`; this file is primarily the bridge between GEM code, fbdev emulation, and scanout backends.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fbdev.c`
- fbdev emulation support: allocates a write-combined GEM buffer, wraps it in a DRM framebuffer, fills `fb_info`, exposes `mmap` via PRIME helpers, and supplies `fb_destroy` cleanup for the fb-helper client.
- Key symbols are `exynos_drm_fb_ops`, `exynos_drm_fbdev_driver_fbdev_probe()`, and `exynos_drm_fbdev_update()`; integration depends on `exynos_drm_framebuffer_init()` and `exynos_drm_gem_create()` with `EXYNOS_BO_WC`.
- Risks/study notes: visible size bookkeeping uses `width * height * cpp[0]` rather than pitch-based allocation length; `screen_buffer` points at `exynos_gem->kvaddr + offset`, so this path requires kernel mapping; pair with `exynos_drm_fbdev.h` for the compile-time hook into `drm_driver`.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fbdev.h`
- Tiny config header that conditionally injects `.fbdev_probe` into `drm_driver` via `EXYNOS_DRM_FBDEV_DRIVER_OPS`.
- Main configuration switch is `CONFIG_DRM_FBDEV_EMULATION`; when disabled, the driver builds with `.fbdev_probe = NULL`.
- Study notes: the macro is consumed in `exynos_drm_drv.c`, so this header matters mostly for build-time composition, not runtime behavior.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fimc.c`
- FIMC IPP backend: programs Samsung FIMC hardware for crop/scale/rotate/format-convert/writeback tasks, registers itself as an Exynos IPP engine, and manages clocks/IRQs/runtime PM around one-shot jobs.
- Important pieces are `struct fimc_context`, `struct fimc_scaler`, the register programming helpers, `fimc_commit()`/`fimc_abort()`, `fimc_irq_handler()`, `fimc_formats[]` plus per-generation limit tables, and the `fimc_mask` module parameter that decides which aliases belong to DRM instead of V4L2.
- Risks/study notes: `fimc_commit()` calls `fimc_set_prescaler()` but ignores its return value; `fimc_bind()` calls `exynos_drm_register_dma()` without checking failure; study flow as `IPP commit -> register programming -> IRQ -> exynos_drm_ipp_task_done()`.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fimd.c`
- Main LCD controller backend for Exynos DRM: creates planes/CRTC, computes pixel-clock divisors, programs timing and window registers, handles vblank/TE/triggering for RGB and i80 command modes, and optionally binds a DPI encoder.
- Important symbols are `struct fimd_driver_data`, `struct fimd_context`, `fimd_crtc_ops`, `fimd_commit()`, `fimd_update_plane()`, `fimd_atomic_enable/disable()`, and per-window format/capability tables; DT match data selects SoC register layout quirks like shadow registers, `VIDOUT_CON`, DP clock, and hardware triggering.
- Risks/study notes: `fimd_bind()` ignores the return value of `exynos_dpi_bind()`; plane updates depend on shadow-protect sequencing around atomic begin/flush; read together with `exynos_drm_crtc.c`, `exynos_drm_plane` code, and `exynos_drm_dpi.c` for full display-pipeline setup.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_g2d.c`
- Userspace-facing 2D accelerator driver: accepts command lists through IOCTLs, validates register writes, maps GEM or pinned userptr buffers to DMA addresses, queues jobs on a software runqueue, and completes them via IRQ-driven DMA command-list execution.
- Key symbols are `struct g2d_data`, `struct g2d_cmdlist_node`, `struct g2d_runqueue_node`, `exynos_g2d_set_cmdlist_ioctl()`, `exynos_g2d_exec_ioctl()`, `g2d_map_cmdlist_gem()`, `g2d_runqueue_worker()`, and the runtime-PM/IRQ path around `g2d_dma_start()`.
- Risks/study notes: `exynos_g2d_set_cmdlist_ioctl()` allocates a cmdlist node before checking `cmd_nr/cmd_buf_nr` limits and returns early without releasing it; `g2d_init_cmdlist()` allocates `node` but never stores it in `g2d->cmdlist_node`, so `g2d_fini_cmdlist()` cannot free that array; the file is security-sensitive because it validates userspace-provided register scripts and pinned user memory.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_g2d.h`
- Public internal header for optional G2D support: exposes IOCTL handlers and per-file open/close hooks when `CONFIG_DRM_EXYNOS_G2D` is enabled.
- When G2D is disabled, all IOCTLs return `-ENODEV` while `g2d_open()`/`g2d_close()` become harmless stubs, allowing the main DRM driver to compile unconditionally against them.
- Study notes: the header is mainly ABI glue for `exynos_drm_drv.c` open/postclose and IOCTL table wiring.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_gem.c`
- Exynos GEM memory manager: allocates DMA-backed GEM buffers with Exynos cache/contiguity flags, exposes create/map/get IOCTLs, supports dumb buffers, implements mmap behavior, and provides PRIME import/export helpers.
- Key symbols are `struct exynos_drm_gem`, `exynos_drm_gem_create()`, `exynos_drm_alloc_buf()`, `exynos_drm_gem_dumb_create()`, `exynos_drm_gem_mmap()`, and PRIME hooks like `exynos_drm_gem_prime_import_sg_table()`; behavior depends on `is_drm_iommu_supported()` and DMA attributes such as `DMA_ATTR_FORCE_CONTIGUOUS` and `DMA_ATTR_WRITE_COMBINE`.
- Risks/study notes: noncontiguous requests are silently downgraded when no IOMMU exists; PRIME SG import accepts only DMA-contiguous mappings and sets contig/noncontig flags heuristically; pair with framebuffer and IPP code to see how `dma_addr`, `cookie`, and `kvaddr` are consumed.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_gem.h`
- Internal GEM header defining `struct exynos_drm_gem`, the `to_exynos_gem()` cast helper, and the API surface used by framebuffer, G2D, and IPP code.
- Important fields are `flags`, `size`, `cookie`, `kvaddr`, `dma_addr`, `dma_attrs`, and optional imported `sgt`; these encode the memory-allocation and DMA-mapping state shared across the driver.
- Study notes: this file is the memory-object contract for the subset; the runtime semantics are implemented in `exynos_drm_gem.c`.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_gsc.c`
- GSC IPP backend: configures Samsung general-scaler hardware for crop/scale/rotate/format-convert tasks, using large built-in filter coefficient tables and per-SoC size/scale limits exposed through the IPP framework.
- Important pieces are `struct gsc_context`, `struct gsc_scaler`, `struct gsc_driverdata`, the `h_coef_8t`/`v_coef_4t` tables, `gsc_commit()`/`gsc_abort()`, and the `gsc_exynos*_drvdata` match entries that define clocks and limits.
- Risks/study notes: `gsc_commit()` ignores the return value from `gsc_set_prescaler()` and still starts hardware; runtime behavior is strongly tied to format-limit tables and rotation-aware size checks, so study it with `exynos_drm_ipp.c` rather than in isolation.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_ipp.c`
- Core IPP framework shared by FIMC/GSC and similar engines: registers IPP devices, enumerates capabilities/formats/limits through IOCTLs, validates task parameters, pins GEM buffers, schedules tasks, manages blocking/nonblocking completion, and emits completion events.
- Key symbols are `exynos_drm_ipp_register()`, `exynos_drm_ipp_get_*_ioctl()`, `exynos_drm_ipp_commit_ioctl()`, `struct exynos_drm_ipp_task`, the parameter map table `exynos_drm_ipp_params_maps[]`, and the scheduling/completion helpers `exynos_drm_ipp_schedule_task()` and `exynos_drm_ipp_task_done()`.
- Risks/study notes: `num_ipp` is incremented on register but never decremented on unregister, so `exynos_drm_ipp_get_res_ioctl()` can report a stale `count_ipps`; `exynos_drm_ipp_task_setup_buffers()` does not release already-pinned source GEMs if destination setup fails; this file is the semantic center for IPP limits, async cleanup, and event delivery.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_ipp.h`
- Shared IPP header defining the backend callback ABI, central `struct exynos_drm_ipp`, task/buffer representations, supported-format descriptors, helper macros for size/scale limit tables, and compile-time stubs when `CONFIG_DRM_EXYNOS_IPP` is disabled.
- Important symbols are `struct exynos_drm_ipp_funcs`, `struct exynos_drm_ipp_task`, `struct exynos_drm_ipp_buffer`, `struct exynos_drm_ipp_formats`, and macros like `IPP_SIZE_LIMIT()` / `IPP_SCALE_LIMIT()`.
- Study notes: read this as the contract between `exynos_drm_ipp.c` and hardware backends; comments describe expected async completion semantics, including the requirement that backends call `exynos_drm_ipp_task_done()`.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_mic.c`
- DRM bridge driver for the MIC block on Exynos5433: programs timing/image-size/output registers from a `videomode`, switches sysreg muxing between RGB and i80 paths, and power-manages the block around bridge `pre_enable`/`post_disable`.
- Key symbols are `struct exynos_mic`, `mic_set_path()`, `mic_sw_reset()`, `mic_mode_set()`, `mic_pre_enable()`, and `exynos_mic_bind()`; integration depends on `to_exynos_crtc(bridge->encoder->crtc)->i80_mode` and on locating the LCD encoder whose `possible_crtcs` matches the LCD CRTC.
- Risks/study notes: `exynos_mic_bind()` uses strict equality on `possible_crtcs`, so encoders with broader masks would be skipped; if `mic_pre_enable()` fails after `mic_set_path(mic, 1)`, the error path only drops runtime PM and does not explicitly clear the mux; study it with the FIMD/i80 command-mode path and bridge attachment order.
