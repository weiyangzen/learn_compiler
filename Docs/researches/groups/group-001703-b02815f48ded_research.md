## `sources/bpf-next/drivers/gpu/drm/lima/lima_regs.h`
Purpose: central register/bitfield catalog for Lima PMU, L2 cache, GP, PP, MMU, VM page-table flags, DLBU, and broadcast blocks. Key symbols are the IRQ mask aggregates (`LIMA_GP_IRQ_MASK_*`, `LIMA_PP_IRQ_MASK_*`) and VM flag bundles (`LIMA_VM_FLAGS_CACHE`, `LIMA_VM_FLAGS_UNCACHE`), which other code can reuse instead of hard-coding bit mixes. Integration/risk: this is ABI-like hardware metadata shared by low-level MMIO code; correctness depends on matching the right Mali variant, and minor naming oddities such as `LIMA_L2_CACHE_ERFCNT_VAL1` deserve cross-checking when used.

## `sources/bpf-next/drivers/gpu/drm/lima/lima_sched.c`
Purpose: implements Lima’s DRM GPU scheduler backend, task lifetime, custom fence allocation, runtime-PM wrapping, timeout handling, recovery, and optional error-state dumping. Important symbols: `lima_fence`, `lima_sched_run_job`, `lima_sched_timedout_job`, `lima_sched_build_error_task_list`, and `lima_sched_pipe_task_done`; the file ties together `drm_sched`, `dma_fence`, MMU switching, L2 flushes, runtime PM, BO references, and tracepoints. Risks/study notes: `lima_sched_task_init()` increments GEM refs before `drm_sched_job_init()` and does not release them on that failure path, so it is worth auditing for a leak; the error-dump path is memory-heavy and copies full BO contents, so study the add/run/timeout/free flow as the core execution pipeline.

## `sources/bpf-next/drivers/gpu/drm/lima/lima_sched.h`
Purpose: public scheduler-side data model for Lima tasks, contexts, pipes, and saved error tasks. Key symbols are `struct lima_sched_task`, `struct lima_sched_pipe`, the fixed maxima (`LIMA_SCHED_PIPE_MAX_*`), and the pipe callback table embedded as function pointers (`task_run`, `task_fini`, `task_error`, `task_recover`, `task_mask_irq`). Integration/risk: this header is the contract between generic scheduling code and per-pipe hardware code; consumers must fill the callback set consistently, and `lima_sched_pipe_mmu_error()` shows the intended error path entry point.

## `sources/bpf-next/drivers/gpu/drm/lima/lima_trace.c`
Purpose: tracepoint instantiation unit for Lima. It only includes `lima_sched.h`, defines `CREATE_TRACE_POINTS`, and pulls in `lima_trace.h`, so its integration role is to emit the actual tracepoint definitions once in the build. Study note: this file is intentionally tiny; the real event schema is in the header.

## `sources/bpf-next/drivers/gpu/drm/lima/lima_trace.h`
Purpose: declares two trace events, `lima_task_submit` and `lima_task_run`, via a shared `DECLARE_EVENT_CLASS(lima_task)`. Key fields captured are fence `context`, `seqno`, and scheduler pipe name from `task->base.sched->name`, making this file the tracing schema for scheduler activity. Risk: both trace fields are declared as `unsigned int`, while fence context/seqno are wider in DRM fence infrastructure, so long-running systems could see truncation in trace output.

## `sources/bpf-next/drivers/gpu/drm/lima/lima_vm.c`
Purpose: implements Lima GPU virtual memory management on top of a software-maintained page directory / page-table tree and `drm_mm` VA allocation. Important symbols are the VA decomposition macros (`LIMA_PDE/PTE/PBE/BTE`), BO-to-VM mapping helpers (`lima_vm_bo_add`, `lima_vm_bo_del`, `lima_vm_get_va`, `lima_vm_map_bo`), and VM object lifecycle (`lima_vm_create`, `lima_vm_release`). Risks/study notes: `lima_vm_bo_del()` assumes the BO is mapped and dereferences `bo_va` without a null check, and `lima_vm_map_page()` always uses cached VM flags; study the allocation/unmap/remove rollback paths carefully because they define driver-visible VA correctness.

## `sources/bpf-next/drivers/gpu/drm/lima/lima_vm.h`
Purpose: exposes Lima VM constants, page-table geometry, reserved VA window definitions, and the `struct lima_vm` layout. Key configuration is the 4 KiB page size, bucket/table sizing (`LIMA_VM_NUM_PT_PER_BT`, `LIMA_VM_NUM_BT`), and reserved top-of-VA region for DLBU (`LIMA_VA_RESERVE_DLBU`). Integration role: this header is the VM API used by scheduling and BO code; the inline `lima_vm_get/put()` kref helpers show the expected ownership model.

## `sources/bpf-next/drivers/gpu/drm/logicvc/Kconfig`
Purpose: build-time enablement for the LogiCVC DRM driver. Important configuration: depends on `DRM` and `OF || COMPILE_TEST`, selects DMA/GEM KMS helpers plus `REGMAP`/`REGMAP_MMIO`, which matches the implementation’s strong reliance on regmap-backed MMIO and DMA GEM objects. Study note: this is a simple platform-driver feature gate with no chip suboptions.

## `sources/bpf-next/drivers/gpu/drm/logicvc/Makefile`
Purpose: object manifest for the LogiCVC driver. It assembles the driver from CRTC, core DRM, interface, layer, mode, and DT parsing units into `logicvc-drm.o`, then binds that aggregate to `CONFIG_DRM_LOGICVC`. Integration role: the file shows the code split and confirms there are no test or helper-only objects outside the main module.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_crtc.c`
Purpose: CRTC implementation for LogiCVC, covering mode validation, atomic enable/disable sequencing, timing register programming, signal polarity setup, vblank interrupt masking, and event delivery. Important symbols are `logicvc_crtc_atomic_enable/disable`, `logicvc_crtc_enable_vblank`, `logicvc_crtc_vblank_handler`, and the helper/func tables wiring this into DRM. Risks/study notes: `logicvc_crtc_mode_valid()` returns `-EINVAL`/`0` instead of DRM `MODE_*` status codes, which is unusual for this API; study the event handoff around `drm_crtc_vblank_get/put()` because it is the core synchronization logic.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_crtc.h`
Purpose: small declaration header for the LogiCVC CRTC wrapper. Key symbol is `struct logicvc_crtc`, which extends `drm_crtc` with a cached pending vblank event pointer, and the two exported functions `logicvc_crtc_vblank_handler()` and `logicvc_crtc_init()`. Integration role: this is the narrow interface consumed by the core driver and interface/layer attach paths.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_drm.c`
Purpose: top-level platform driver for LogiCVC, handling probe/remove/shutdown, regmap setup, reserved-memory hookup, clock enablement, IRQ registration, DT config parsing, KMS object initialization, and DRM device registration. Important symbols include `logicvc_drm_probe`, `logicvc_drm_irq_handler`, `logicvc_drm_config_parse`, `logicvc_clocks_prepare`, and `logicvc_drm_caps_match`, which are the main bring-up path. Risks/study notes: capability matching is version-based and permissive, optional clocks are handled inline, and the file is the best place to study driver construction order from MMIO/IRQ to planes/CRTC/interface/mode registration.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_drm.h`
Purpose: shared driver-wide types and configuration enums for LogiCVC. Key symbols are the display interface/colorspace enums, `struct logicvc_drm_config`, `struct logicvc_drm_caps`, and `struct logicvc_drm`, which aggregates regmap, clocks, layers, CRTC, and interface state. Integration role: this header is the central object model passed through every other LogiCVC source file.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_interface.c`
Purpose: implements the encoder/connector side of LogiCVC, including panel/bridge discovery, encoder/connector type selection from DT config, power-on video enable, and optional native connector support. Important symbols are `logicvc_interface_init`, `logicvc_interface_attach_crtc`, the encoder helper callbacks, and the interface-type mapping helpers. Risks/study notes: `drm_panel_prepare()` / `drm_panel_enable()` return values are ignored, and native-connector mode enumeration is explicitly unimplemented except for panel-backed paths.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_interface.h`
Purpose: declarations for the LogiCVC display interface wrapper. Key symbol is `struct logicvc_interface`, which owns a DRM encoder, DRM connector, and optional panel/bridge pointers; exported functions are `logicvc_interface_init()` and `logicvc_interface_attach_crtc()`. Integration role: this header defines the bridge between the core `logicvc_drm` object and external display endpoints.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_layer.c`
Purpose: plane/layer implementation for LogiCVC, covering supported format tables, per-layer DT parsing, plane atomic check/update/disable, optional buffer-offset decomposition for non-address-capable IP, alpha programming, z-order, and layer discovery/registration. Important symbols are `logicvc_layer_buffer_find_setup`, `logicvc_layer_formats_lookup`, `logicvc_layer_init`, and the plane helper callbacks. Risks/study notes: buffer setup arithmetic truncates physical-address deltas to `u32`, and the path for non-`layer_address` hardware is strict about reserved-memory layout; study the layer-address-capable vs offset-based split because it drives most conditionals in this file.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_layer.h`
Purpose: public layer/plane types and helpers for LogiCVC. Key symbols are `struct logicvc_layer_config`, `struct logicvc_layer_formats`, `struct logicvc_layer`, and `struct logicvc_layer_buffer_setup`, plus lookup/init helpers used by the rest of the driver. Integration role: this header defines the plane-side state machine that `logicvc_crtc.c`, `logicvc_mode.c`, and the core driver depend on.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_mode.c`
Purpose: KMS mode-config bring-up and teardown for LogiCVC. Important symbols are `logicvc_mode_init()` and `logicvc_mode_fini()`, which initialize vblank handling, derive preferred framebuffer depth from the primary layer format, set width/height limits, bind mode_config funcs, and enable KMS polling. Study note: this file is intentionally thin; most hardware-specific behavior lives in CRTC/layer/interface code.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_mode.h`
Purpose: declaration header for LogiCVC mode-config setup. It only exports `logicvc_mode_init()` and `logicvc_mode_fini()`, making its integration role purely structural. Study note: use it as the entry point for KMS registration order, not for hardware detail.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_of.c`
Purpose: DT property schema parser for LogiCVC, with string-to-value conversion tables and typed parsing helpers for driver and layer properties. Important symbols are `logicvc_of_properties[]`, `logicvc_of_property_parse_u32`, `logicvc_of_property_parse_bool`, and `logicvc_of_node_is_layer()`. Risks/study notes: `LOGICVC_OF_PROPERTY_LAYER_COLORSPACE` advertises `yuv` in the string table but its allowed range is RGB-only, so the visible code suggests a config/schema inconsistency worth checking.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_of.h`
Purpose: declarations for the LogiCVC DT parsing layer. Key content is the `enum logicvc_of_property_index`, plus `logicvc_of_property_sv` / `logicvc_of_property` descriptors and exported parse helpers. Integration role: this header is the shared DT schema index used by both top-level and per-layer config parsing.

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_regs.h`
Purpose: register/bitfield definitions for the LogiCVC controller, including timing registers, control bits, interrupt bits, power control, IP version parsing, per-layer registers, and layout limits. Important symbols are `LOGICVC_CTRL_*`, `LOGICVC_INT_*`, `LOGICVC_POWER_CTRL_*`, `LOGICVC_LAYER_*`, and helper macros like `LOGICVC_BUFFER_SEL_VALUE()`. Integration role: hardware programming code in the CRTC/layer/interface/core files relies on this as its MMIO ABI map.

## `sources/bpf-next/drivers/gpu/drm/loongson/Kconfig`
Purpose: build-time enablement for the Loongson DRM driver. Important configuration: requires `DRM && PCI`, supports `LOONGARCH || MIPS || COMPILE_TEST`, and selects TTM, KMS helpers, and I2C bit-banging support, which matches the driver’s TTM memory management and GPIO-I2C DDC code. Study note: this is the top-level switch for a multi-file PCI DRM stack with no per-chip menu split.

## `sources/bpf-next/drivers/gpu/drm/loongson/Makefile`
Purpose: object manifest for the Loongson DRM module. It groups the driver into benchmarking, CRTC, debugfs, core driver, GEM/TTM, PLL, I2C, IRQ, output, plane, probe, and module entrypoint objects, then links them into `loongson.o`. Integration role: the file makes the architecture clear: `lsdc_*` is the controller implementation, while `loongson_*` provides chip description and module glue.

## `sources/bpf-next/drivers/gpu/drm/loongson/loongson_device.c`
Purpose: static chip-description table for supported Loongson graphics/display variants. Important symbols are the two `lsdc_kms_funcs` tables, the `loongson_gfx_desc` instances for LS7A1000 and LS7A2000, and `lsdc_device_probe()`, which maps PCI ID-derived chip IDs to descriptor records. Integration role: this is the dispatch layer that selects per-chip limits and function tables before the generic DRM probe path runs.

## `sources/bpf-next/drivers/gpu/drm/loongson/loongson_module.c`
Purpose: module entry/exit and module parameters for the Loongson driver. Important symbols are the `modeset` and `vblank` parameters, `loongson_module_init()`, and `lsdc_pci_driver` registration gating via `video_firmware_drivers_only()`. Integration role: this is standard PCI DRM module glue; `loongson_vblank` is a visible runtime/configuration switch consumed later by the driver.

## `sources/bpf-next/drivers/gpu/drm/loongson/loongson_module.h`
Purpose: tiny shared header exposing the module-global `loongson_vblank` flag and the PCI driver object. Integration role: it lets the main driver use module policy without duplicating declarations. Study note: this is purely linkage-facing.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_benchmark.c`
Purpose: debug/benchmark helper measuring CPU-side copy throughput between GTT and VRAM-backed BOs. Important symbols are the copy procedures, `lsdc_benchmark_copy()`, and `lsdc_show_benchmark_copy()`, which allocate pinned BOs, map them, perform repeated copies, and print MB/s. Risk: throughput divides by elapsed milliseconds and can divide by zero for very short runs; this is tooling/debug code, not display-path logic.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_benchmark.h`
Purpose: declaration header for the benchmark/debug printer entrypoint. It exports only `lsdc_show_benchmark_copy()`, so its role is to let debugfs code call into the benchmark unit. Study note: no hardware state lives here.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_crtc.c`
Purpose: CRTC implementation for Loongson, including per-chip hardware op tables, mode programming, vblank enable/disable, scanout position, hardware resets, PLL parameter integration, debugfs register views, and DRM atomic callbacks. Important symbols are the `lsdc_crtc_hw_ops` tables, `lsdc_crtc_mode_valid`, `lsdc_pixpll_atomic_check`, `lsdc_crtc_mode_set_nofb`, and the `ls7a1000_crtc_init` / `ls7a2000_crtc_init` entrypoints. Risks/study notes: this file is the heart of the KMS path and carries chip quirks such as anchored-CRTC recovery and optional hardware vblank counters; it is the best place to study how register ops, PLL state, and DRM atomic state join up.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_debugfs.c`
Purpose: device-level debugfs integration for Loongson DRM. Important symbols are the info callbacks (`lsdc_identify`, `lsdc_show_mm`, `lsdc_show_gfxpll_clock`, `lsdc_show_benchmark`, `lsdc_pdev_enable_io_mem`) and `lsdc_debugfs_init()`, which binds them plus TTM debugfs. Risks/study notes: `dc_enable` actively writes PCI command bits, so this is not read-only diagnostics; it is useful for observability but not neutral instrumentation.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_drv.c`
Purpose: top-level PCI DRM driver for Loongson LSDC, handling DRM driver registration, mode_config setup, VRAM discovery, TTM/GEM init, MMIO mapping, KMS object bring-up, IRQ/vblank setup, client setup, and suspend/resume/freeze logic. Important symbols are `lsdc_modeset_init`, `lsdc_get_dedicated_vram`, `lsdc_create_device`, `lsdc_pci_probe`, and the PM helpers. Risks/study notes: VRAM discovery assumes a companion GPU at BDF `00:06.0`, so the bring-up path is platform-topology-sensitive; the freeze path manually unpins VRAM BOs before `drm_mode_config_helper_suspend()`, making memory ownership transitions worth studying closely.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_drv.h`
Purpose: central shared header for the Loongson driver stack. Important symbols are the descriptor types (`lsdc_desc`, `loongson_gfx_desc`), all major runtime objects (`lsdc_device`, `lsdc_crtc`, `lsdc_primary`, `lsdc_cursor`, `lsdc_display_pipe`), ops tables, conversion helpers, and MMIO accessor inlines. Integration role: this is the internal ABI for every `lsdc_*` translation unit and the best map of object relationships.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_gem.c`
Purpose: GEM/PRIME object implementation on top of TTM-backed `lsdc_bo` objects. Important symbols are `lsdc_gem_object_create`, PRIME pin/unpin/get_sg_table helpers, `lsdc_dumb_create`, and vmap/mmap support through `drm_gem_object_funcs`. Risks/study notes: object creation optionally clears VRAM BOs but not imported SG objects, tracks all BOs in a driver list for debug/suspend paths, and contains a cosmetic parameter typo (`kerenl`) that is harmless but worth noting during grep-based study.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_gem.h`
Purpose: declaration header for GEM/PRIME entrypoints and debug helpers. Key exported APIs are `lsdc_prime_import_sg_table`, `lsdc_dumb_create`, `lsdc_gem_init`, `lsdc_show_buffer_object`, and `lsdc_gem_object_create`. Integration role: this is the boundary between core DRM ioctls / fb helpers and the TTM-backed BO implementation.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_gfxpll.c`
Purpose: implementation of the shared GFX PLL object used for display controller, GMC, and GPU clock reporting. Important symbols are the register bitfield union, `loongson_gfxpll_get_rates`, `loongson_gfxpll_print`, `loongson_gfxpll_init`, and `loongson_gfxpll_create()`. Risk/study notes: `loongson_gfxpll_update()` is a stub (`TODO`), so this file is currently read-mostly/inspection-oriented rather than a full clock-control implementation.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_gfxpll.h`
Purpose: type and function declarations for the shared GFX PLL wrapper. Key symbols are `struct loongson_gfxpll_parms`, `struct loongson_gfxpll_funcs`, and `struct loongson_gfxpll`, plus the factory `loongson_gfxpll_create()`. Integration role: this header formalizes the clock-reporting/control abstraction stored in `lsdc_device`.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_i2c.c`
Purpose: software GPIO-I2C implementation for Loongson display outputs, used for DDC/EDID access. Important symbols are the low-level pin set/get helpers, `lsdc_create_i2c_chan()`, and the `i2c_algo_bit_data` wiring against dedicated DC GPIO registers under spinlock protection. Risks/study notes: invalid `index` returns without freeing the freshly allocated `li2c`, so there is a small leak path; otherwise this file is the DDC plumbing used by output initialization.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_i2c.h`
Purpose: declarations for the GPIO-I2C wrapper object and channel-creation API. Key symbol is `struct lsdc_i2c`, which stores the Linux adapter, bit-banging callbacks, MMIO register pointers, and pin masks. Integration role: this header lets the main driver and output code reference DDC channels without knowing the bit-banging details.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_irq.c`
Purpose: IRQ handlers for LS7A1000- and LS7A2000-style display controllers. Important symbols are `ls7a2000_dc_irq_handler()` and `ls7a1000_dc_irq_handler()`, which differ mainly in how interrupt status is acknowledged (write-1-to-clear vs write-0-clearing specific bits) before forwarding vblank events to DRM. Study note: the file documents a hardware-generation semantic split that other register code must respect.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_irq.h`
Purpose: declaration header for the two Loongson DC IRQ handlers. Integration role: this is a small linkage surface consumed by chip descriptors in `loongson_device.c`. Study note: no state, only the per-generation handler prototypes.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_output.h`
Purpose: shared declarations for per-chip output initialization. It exposes `ls7a1000_output_init()` and `ls7a2000_output_init()` as the chip-specific hooks that populate encoder/connector objects for each display pipe. Integration role: the KMS function tables point here during generic modeset bring-up.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_output_7a1000.c`
Purpose: output implementation for LS7A1000, modeling each pipe as a DVO-driven DPI/TMDS-style encoder+connector with optional DDC-based mode detection. Important symbols are the connector mode/detect helpers, the two encoder reset callbacks that program DVO config registers, and `ls7a1000_output_init()`. Study notes: the code assumes transparent external encoders and has no explicit non-transparent bridge model, so it is a simplified output stack centered on DVO plus EDID probing.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_output_7a2000.c`
Purpose: output implementation for LS7A2000, covering HDMI/VGA-capable pipes, connector detection, HDMI PHY/interface enable/disable, AVI infoframe programming, per-connector debugfs, and HDMI PHY PLL setup. Important symbols are `ls7a2000_hdmi_atomic_mode_set`, `ls7a2000_hdmi_phy_pll_config`, `ls7a2000_hdmi_set_avi_infoframe`, and `ls7a2000_output_init()`. Risks/study notes: the AVI infoframe packing path uses raw pointer casts into a byte buffer and depends on register layout details, so it is sensitive to alignment/endianness assumptions; the HDMI register definitions used here are worth cross-checking because the register map is dense and easy to mistype.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_pixpll.c`
Purpose: pixel-PLL implementation per display pipe, including a lookup table for common clocks, brute-force parameter search, MMIO register programming, lock polling, and runtime rate reporting. Important symbols are `pixpll_parms_table`, `lsdc_pixel_pll_compute`, `lsdc_pixpll_update`, `lsdc_pixpll_get_freq`, and `lsdc_pixpll_init()`. Study notes: this file is a self-contained clock solver/programmer and a key dependency of CRTC atomic checks; the fallback search enforces simple PLL bounds and returns the closest value under a 1 MHz tolerance.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_pixpll.h`
Purpose: declarations for the pixel PLL abstraction and parameter structure. Key symbols are `struct lsdc_pixpll_parms`, `struct lsdc_pixpll_funcs`, and `struct lsdc_pixpll`, plus the init entrypoint used by CRTC setup. Integration role: this header defines the PLL contract that the CRTC code consumes during mode validation and programming.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_plane.c`
Purpose: primary and cursor plane implementation for Loongson, including supported formats/modifiers, framebuffer pin/unpin, primary plane scanout programming, cursor programming, async cursor update support, and per-chip hardware-op tables. Important symbols are `lsdc_plane_prepare_fb`, `lsdc_primary_atomic_update`, the cursor atomic helper sets, and the `lsdc_primary_plane_hw_ops` / `ls7a1000_cursor_hw_ops` / `ls7a2000_cursor_hw_ops` tables. Risks/study notes: `lsdc_cursor_plane_atomic_async_update()` assigns `new_fb = plane->state->fb` instead of the new state’s FB, which makes the BO-address update logic suspicious; this file is otherwise the core bridge from DRM plane state to hardware scanout registers.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_probe.c`
Purpose: CPU/platform identification helper for Loongson systems. The main symbol is `loongson_cpu_get_prid()`, which reads PRID differently on LoongArch vs MIPS and splits implementation/revision fields for higher-level policy/debug use. Integration role: this is auxiliary platform introspection, currently used by debugfs reporting.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_probe.h`
Purpose: declaration header for `loongson_cpu_get_prid()`. Integration role: allows other units to query CPU implementation/revision without embedding arch-specific asm. Study note: minimal linkage-only header.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_regs.h`
Purpose: master hardware register and bitfield map for Loongson display controllers, including PLLs, CRTC registers, interrupts, DVO, cursors, GPIO-I2C, HDMI PHY/interface/infoframe registers, and vblank counters. Important symbols include `CFG_*`, `INT_*`, `CURSOR_*`, `HDMI_*`, per-pipe register offsets, and chip config-register bases; most MMIO programming elsewhere is just structured use of this file. Risks/study notes: this is effectively the driver’s hardware ABI, and dense HDMI definitions such as the `LSDC_HDMI1_AVI_*` block are the kind of area to audit carefully when behavior looks wrong.
