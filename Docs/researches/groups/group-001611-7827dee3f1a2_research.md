## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_wb_connector.c`
Implements Komeda DRM writeback connector/encoder glue: `komeda_wb_init_data_flow()` derives writeback flow from the compositor output, `komeda_wb_encoder_atomic_check()` validates active CRTC/writeback job and suppresses needless full modesets when only the writeback connector changed, and `komeda_wb_connector_add()` registers formats and color capabilities from the writeback layer/improc. Dependencies are DRM writeback helpers plus Komeda pipeline builders such as `komeda_build_wb_data_flow()` and `komeda_complete_data_flow_cfg()`. Risk/study notes: mode enumeration is intentionally empty, connector always reports connected, and correctness depends on unseen Komeda data-flow builders and layer format tables.

## `sources/bpf-next/drivers/gpu/drm/arm/hdlcd_crtc.c`
Defines HDLCD CRTC and primary plane behavior for a simple RGB scanout engine: mode programming writes timing/polarity/bus/pixel-format registers, atomic enable/disable gates the pixel clock and vblank, and the plane update path only programs base/stride/line count. Key symbols are `supported_formats[]`, `hdlcd_set_pxl_fmt()`, `hdlcd_crtc_mode_set_nofb()`, `hdlcd_plane_atomic_check()`, and `hdlcd_setup_crtc()`. Dependencies are DRM atomic helpers, DMA GEM framebuffer helpers, and register macros from `hdlcd_regs.h`; risk areas are the limited format table, no scaling support, the early return inside `for_each_new_crtc_in_state`, and `WARN_ON(!format)` degrading unsupported formats to a no-op rather than a hard failure.

## `sources/bpf-next/drivers/gpu/drm/arm/hdlcd_drv.c`
Top-level HDLCD platform/DRM driver: probes resources, validates hardware version, sets mode-config bounds, installs IRQ handling, binds encoder components, manages runtime PM/vblank/polling, and exposes small debugfs counters. Important pieces are `hdlcd_irq()`, `hdlcd_load()`, `hdlcd_setup_mode_config()`, and the component master bind/unbind path in `hdlcd_drm_bind()`/`hdlcd_drm_unbind()`. Integration is classic DRM atomic+fbdev DMA with optional reserved memory; risks/study notes are cleanup ordering across bind failures, the hard 32-bit DMA mask, and dependence on a single remote OF graph endpoint.

## `sources/bpf-next/drivers/gpu/drm/arm/hdlcd_drv.h`
Header for HDLCD runtime state and MMIO helpers. `struct hdlcd_drm_private` owns the embedded `drm_device`, MMIO base, clock, CRTC/plane, IRQ, and optional debug counters; `hdlcd_write()`/`hdlcd_read()` are the core register accessors used everywhere else. Study note: the header declares `hdlcd_set_scanout()` but this subset does not show a definition.

## `sources/bpf-next/drivers/gpu/drm/arm/hdlcd_regs.h`
Pure register/bitfield definition file for the HDLCD controller, including timing, framebuffer, interrupt, polarity, pixel-format, bus, and size-limit constants. It is ABI-relevant because all MMIO programming in the HDLCD driver uses these offsets and masks directly. Risk/study note: max resolution and bytes-per-pixel encoding are hardcoded assumptions here, so any hardware variant mismatch would surface as subtle register programming bugs.

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_crtc.c`
Implements Mali-DP CRTC logic: clock validation, runtime-PM-backed enable/disable, atomic validation for gamma/CTM/scaling/rotation-memory, custom CRTC state duplication, and vblank IRQ control. Key symbols are the gamma `segments[]` table, `malidp_generate_gamma_table()`, `malidp_crtc_atomic_check_gamma()`, `malidp_crtc_atomic_check_ctm()`, `malidp_crtc_atomic_check_scaling()`, and `malidp_crtc_atomic_check()`. Integration depends on custom `malidp_crtc_state`, hardware callbacks from `malidp_hw`, and the writeback connector mask tweak; risks are the rotation-memory ordering assumption, gamma requiring grayscale-only LUTs, CTM range conversion complexity, and scaling engine support for only one plane at a time.

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_drv.c`
Core Mali-DP DRM driver: builds mode config, custom atomic commit tail, validates AFBC framebuffer layout/size, initializes CRTC and writeback, installs DE/SE IRQs, exposes debugfs/sysfs, and handles runtime/system PM plus component binding. Important symbols are `malidp_atomic_commit_tail()`, `malidp_set_and_wait_config_valid()`, AFBC validators, `malidp_dumb_create()`, and `malidp_bind()`. Dependencies include `malidp_hw`, `malidp_mw`, DMA GEM helpers, reserved memory, and DT properties like `arm,malidp-output-port-lines`; risks are timeout-sensitive config-valid sequencing, strict DT/hardware ID matching, AFBC size math correctness, and many cleanup branches around PM/IRQ/component state.

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_drv.h`
Declares the Mali-DP driver’s shared state and per-plane/per-CRTC extensions to DRM atomic state. Core symbols are `struct malidp_drm`, `struct malidp_plane`, `struct malidp_plane_state`, `struct malidp_crtc_state`, config-valid constants, and the `MALIDP_ROTATED_MASK` helper. Integration role is to bridge generic DRM objects with hardware-specific validation/programming; study note: many later algorithms rely on these extra fields being kept in sync during duplicate/reset/destroy hooks.

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_hw.c`
Hardware-variant backend for DP500/550/650: defines per-variant format tables, layer maps, AFBC modifiers, scaling coefficient tables, query/config-mode/modeset hooks, rotation-memory sizing, memwrite enable/disable, IRQ handlers, and the `malidp_device[]` ops table. Critical symbols are `malidp_hw_get_format_id()`, `malidp_format_get_bpp()`, `malidp*_query_hw()`, `malidp*_modeset()`, `malidp_de_irq()`/`malidp_se_irq()`, and the variant-specific memwrite/config-valid behavior. Risks/study notes: lots of hardware-specific magic constants and state machines (`MW_*`), AFBC/format special cases, PM-suspended IRQ sharing paths, and correctness hinging on register-map differences encoded in `malidp_device[]`.

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_hw.h`
Shared hardware abstraction header for Mali-DP. It defines block/layer enums, format/layer/regmap structs, scaler config, feature bits, the `struct malidp_hw` vtable, `struct malidp_hw_device`, MMIO/IRQ helpers, pitch-alignment logic, scaling coefficient selection, enhancer coefficient initialization, AFBC modifier masks, and exported IRQ/format APIs. Integration role is central: almost every Mali-DP source file consumes these contracts; study note is that `bus_align_bytes`, MMU control offsets, and feature bits materially drive validation rules in plane/writeback code.

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_mw.c`
Implements Mali-DP writeback (“memwrite”) connector state, mode validation, encoder atomic validation, connector registration, and commit-time handoff to hardware memwrite ops. Key symbols are `struct malidp_mw_connector_state`, `malidp_mw_encoder_atomic_check()`, `get_writeback_formats()`, and `malidp_mw_atomic_commit()`. Dependencies are DRM writeback helpers, DMA GEM address extraction, and `hw->enable_memwrite()/disable_memwrite()`; risks include the hard rejection of modifiers, size equality requirement with the CRTC mode, and one-time RGB→YUV coefficient initialization state living in duplicated connector state.

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_mw.h`
Small header exporting writeback connector init and atomic commit entry points. Its integration role is simply to let the main driver and hardware-commit path invoke memwrite setup without exposing connector-state internals. Study note: all substantive behavior lives in `malidp_mw.c`.

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_planes.c`
Defines Mali-DP plane lifecycle, modifier validation, scaling negotiation, MMU prefetch heuristics, AFBC programming, YUV→RGB programming, pitch/base-address setup, blending/rotation rules, and plane creation. Important symbols are `malidp_format_mod_supported()`, `malidp_de_plane_check()`, `malidp_mmu_prefetch_select_mode()`, `malidp_de_plane_update()`, and `malidp_de_planes_init()`. Dependencies span IOMMU page-size info, AFBC register macros, custom plane/CRTC state, and hardware feature flags; risks are numerous format/modifier corner cases, rotation-memory coupling to CRTC validation, AFBC crop vs DMA base-address split behavior, and SMART-layer capability exceptions.

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_regs.h`
Register and bitfield definitions for Mali-DP500/550/650 DE/SE/DC blocks, IRQs, scaling engine, memwrite, MMU prefetch, AFBC decoder, and address-space layouts. It is the low-level ABI map the whole Mali-DP driver programs against. Study note: this file encodes major product differences; reading it alongside `malidp_hw.c` is the shortest path to understanding variant handling.

## `sources/bpf-next/drivers/gpu/drm/armada/Kconfig`
Introduces `CONFIG_DRM_ARMADA` as a tristate ARM/MMU/clock-dependent DRM driver, selects KMS/client/fbdev helper pieces, and documents the intended Marvell Armada LCD controller scope. Integration role is build-time gating for the entire Armada subtree. Risk/study note: nothing runtime-specific here, but it constrains the driver to ARM-class MMU systems.

## `sources/bpf-next/drivers/gpu/drm/armada/Makefile`
Build manifest for the Armada DRM module. It always links the core CRTC/driver/GEM/framebuffer/overlay/plane/trace logic plus `armada_510.o`, and conditionally adds debugfs/fbdev support. Study note: only the 510 variant object is listed in this subset, so variant expansion would start here.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_510.c`
Variant backend for Armada 510/Dove LCD hardware: discovers named clocks, tweaks watermark/SRAM behavior, initializes SPU advanced register defaults, defines clock-source selection policy, and provides enable/disable hooks. Key symbols are `struct armada510_variant_data`, `armada510_clocking`, `armada510_crtc_compute_clock()`, and `armada510_ops`. Risks/study notes: clock-name matching is string-based, only some sources are settable, and clock handoff via `swap(dcrtc->clk, res.clk)` is subtle but central to later enable/disable behavior.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_crtc.c`
Main Armada CRTC implementation: mode validation/fixup, timing register calculation including interlaced odd/even-field handling, IRQ/vblank/event delivery, gamma SRAM programming, atomic begin/flush/enable/disable, hardware cursor upload/move, and component bind-time CRTC creation. Important symbols are `armada_drm_crtc_mode_set_nofb()`, `armada_drm_crtc_irq()`, `armada_drm_update_gamma()`, `armada_drm_crtc_cursor_update()`, `armada_crtc_select_clock()`, and `armada_drm_crtc_create()`. Integration spans variant callbacks, overlay/primary plane init, debugfs, and port-based component binding; risks are the intricate interlace timing rewrites, deferred register application on `DUMB_FRAMEDONE`, cursor SRAM format quirks, and manual IRQ/event/vblank sequencing.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_crtc.h`
Defines Armada CRTC private state, queued-register helper macros, and the small clock-selection API contract used by variants. `struct armada_crtc` stores variant hooks/data, MMIO base, per-field timing cache, cursor state, IRQ state, pending atomic register batches, and pending flip event. Study note: the register queue macros (`armada_reg_queue_*`) explain much of the deferred programming style in `armada_crtc.c`.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_debugfs.c`
Adds debugfs for GEM linear allocator state and per-CRTC register inspection/modification. Important symbols are `armada_debugfs_gem_linear_show()`, `armada_debugfs_crtc_reg_show()`, `armada_debugfs_crtc_reg_write()`, and `armada_drm_debugfs_init()`. Risk/study note: `armada-regs` permits raw register writes in a narrow range, so it is a powerful but hazardous live-debug interface.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_drm.h`
Shared Armada driver header with small helpers and core private/variant structs. `armada_updatel()` is the standard masked-write helper, `armada_pitch()` encodes the 128-byte pitch alignment policy, `struct armada_variant` abstracts per-SoC hooks, and `struct armada_private` owns global DRM/MM state and properties. Integration role is foundational across the Armada sources; study note: framebuffer sizing and property wiring depend on declarations not shown here.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_drv.c`
Top-level Armada DRM master driver: allocates the DRM device, finds linear graphics memory from platform resources, removes firmware framebuffers, initializes mode config and linear `drm_mm`, binds all subcomponents, registers vblank/polling/device nodes, and handles shutdown/unbind. Key symbols are `armada_drm_bind()`, `armada_add_endpoints()`, `armada_drm_probe()`, and the paired LCD/DRM platform drivers. Risks/study notes: it assumes exactly one large memory resource for scanout backing, has two probe paths (`drm_of_component_probe` or platform-data matching), and cleanup correctness depends on ordering across component and mode-config teardown.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_fb.c`
Armada framebuffer creation and DRM fourcc→hardware-format translation. `armada_framebuffer_create()` maps DRM pixel formats to Armada `fmt/mod` register values, builds a `drm_framebuffer`, and pins one GEM object; `armada_fb_create()` validates plane-handle usage, maps imported buffers if needed, and rejects scanout objects without a usable device address. Risks/study notes: multi-plane support is limited to all planes sharing one handle, hardware format coverage is explicit and finite, and scanout requires imported buffers to collapse to a single mapped region.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_fb.h`
Small framebuffer header declaring `struct armada_framebuffer` and helpers to create or cast framebuffer objects. The extra `fmt` and `mod` fields carry Armada-specific scanout encoding derived in `armada_fb.c`. Study note: this is the point where generic DRM framebuffer metadata starts carrying hardware-facing scanout state.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_fbdev.c`
fbdev emulation probe path for Armada: allocates a private GEM-backed dumb buffer, forces linear backing/mapping, wraps it in an Armada framebuffer, and fills `fb_info`/helper ops. Important symbols are `armada_fbdev_fb_destroy()` and `armada_fbdev_driver_fbdev_probe()`. Risks/study notes: this path assumes successful CPU mapping of private GEM memory and inherits the driver’s custom pitch policy via `armada_pitch()`.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_gem.c`
Implements Armada GEM memory management, mmap faulting, dumb buffers, private ioctls, and dma-buf PRIME import/export. Core symbols are `armada_gem_linear_back()`, `armada_gem_dumb_create()`, `armada_gem_create_ioctl()`, `armada_gem_pwrite_ioctl()`, `armada_gem_prime_map_dma_buf()`, and `armada_gem_map_import()`. Integration spans the linear reserved-memory allocator, page-backed small objects, shmem-backed GEM, and PRIME; risks are the mixed backing models, imported-buffer restriction to a single contiguous DMA segment, and manual CPU mapping assumptions for cursor/pwrite paths.

## `sources/bpf-next/drivers/gpu/drm/armada/armada_gem.h`
Header for Armada GEM object layout and exported helpers. `struct armada_gem_object` tracks CPU mapping, physical/device addresses, backing type (`linear`, `page`, or imported `sgt`), and an optional live-update callback used by cursor writes. Study note: understanding these fields is necessary to follow how scanout, fbdev, cursor upload, and PRIME import all share the same object type.
