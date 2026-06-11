## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_crtc.c`
- **Purpose:** Implements VC4 DRM CRTC support around the PixelValve (PV), including PV timing programming, HVS channel/display-list coordination, vblank IRQs, async page flips, state duplication/reset, and platform/component binding.
- **Important symbols/config:** `CRTC_READ/WRITE` guard raw register access with `kunit_fail_current_test()`. `vc4_crtc_get_scanout_position()` derives PV scanout from HVS status plus COB/FIFO depth. `vc4_get_fifo_full_level()` encodes generation- and format-specific FIFO thresholds, including BCM2711 PV4 and VC4_GEN_4 quirks. `vc4_crtc_config_pv()` is the main timing register programmer for progressive/interlaced, DSI, HDMI, and VEC cases.
- **Dependencies:** Heavy DRM atomic/vblank helpers, VC4 HVS helpers (`vc4_hvs_atomic_*`, `vc4_hvs_stop_channel`, FIFO/frame count reads), encoder callbacks via `struct vc4_encoder`, and register field macros from `vc4_regs.h`.
- **Integration role:** This is the display pipeline midpoint: HVS composes pixels, CRTC/PV turns them into timings, encoder-specific hooks finish output enable/disable. DT match data (`bcm2835_pv*`, `bcm2711_pv*`, `bcm2712_pv*`) maps each PV instance to FIFO depth, HVS output, available channels, and legal encoder types.
- **Risks:** Many hardware-generation branches and magic timing/FIFO constants are empirical. `vc4_crtc_disable()` includes a hard `mdelay(20)` for BCM2711 stuck-pixel avoidance. Async page flip has split gen4/gen5+ cleanup paths and manual BO usecount balancing, which is easy to regress.
- **Study notes:** Follow enable/disable order first: `atomic_enable()` -> HVS enable -> encoder pre-hooks -> `vc4_crtc_config_pv()` -> `PV_CONTROL_EN` -> `PV_VCONTROL_VIDEN`; disable does the reverse and sends pending vblank events. For page flips, compare normal `drm_atomic_helper_page_flip()` with the custom fence-driven async path.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_debugfs.c`
- **Purpose:** Adds VC4 debugfs files during DRM device registration and provides a generic register-dump file helper.
- **Important symbols/config:** `vc4_debugfs_init()` conditionally installs HVS, BO, and V3D debugfs entries. `vc4_debugfs_add_regset32()` wraps `drm_debugfs_add_file()` for `debugfs_regset32`.
- **Dependencies:** DRM debugfs core, `drm_dev_enter()/drm_dev_exit()` for safe MMIO access, and per-block init helpers like `vc4_hvs_debugfs_init()`.
- **Integration role:** Shared utility used by CRTC/DPI/DSI late-register hooks to expose per-block register snapshots without duplicating seq-file code.
- **Risks:** Small file, but register dumping depends on valid runtime MMIO access; callers must provide stable `debugfs_regset32` storage.
- **Study notes:** This file is mainly infrastructure; the interesting part is where other VC4 blocks call `vc4_debugfs_add_regset32()`.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_dpi.c`
- **Purpose:** Implements the DPI encoder block for parallel display output, including bus-format selection, sync polarity programming, clock management, bridge attachment, and component bind.
- **Important symbols/config:** `DPI_C` bitfields define pixel order, output format, sync inversion/disable, and enable. `vc4_dpi_encoder_enable()` derives the control word from connector `display_info.bus_formats` and `bus_flags`, then sets the pixel clock to `mode->clock * 1000`.
- **Dependencies:** DRM encoder/bridge APIs, connector enumeration for bus format lookup, `devm_clk_get()` for `core` and `pixel` clocks, and VC4 debugfs/register helpers.
- **Integration role:** Presents as `VC4_ENCODER_TYPE_DPI`; once attached to a bridge/panel from DT, it becomes a legal sink for PixelValve outputs selected in `vc4_crtc.c`.
- **Risks:** Assumes the first connector bus format represents the whole bridge chain. Unsupported bus formats only log errors and keep defaults. Interlace is explicitly rejected in `mode_valid()`.
- **Study notes:** The key path is `vc4_dpi_bind()` -> encoder init -> `vc4_dpi_init_bridge()`, then runtime behavior is almost entirely in `vc4_dpi_encoder_enable()`.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_drv.c`
- **Purpose:** Top-level VC4/VC5 DRM driver entrypoint: allocates the DRM device, selects generation-specific driver ops, binds all subcomponents, coordinates firmware handoff, and registers the DRM device.
- **Important symbols/config:** `vc4_drm_driver` exposes render/GEM/ioctl support for gen4; `vc5_drm_driver` is modeset/GEM-only. `vc4_match_add_drivers()` discovers component devices by platform driver. `component_drivers[]` encodes the required bind order.
- **Dependencies:** Linux component framework, DRM core/fbdev helpers, Raspberry Pi firmware interface, DMA configuration from OF, and all VC4 subdrivers (`hvs`, `hdmi`, `vec`, `dpi`, `dsi`, `txp`, `crtc`, `v3d`).
- **Integration role:** Central assembly point for the display/GPU stack. `vc4_drm_bind()` sets DMA masks, initializes GEM/BO cache for gen4, binds components, loads KMS, disables boot-time CRTCs, registers the device, and creates a client framebuffer.
- **Risks:** Generation split is critical: gen4 keeps V3D render ioctls and file-private state, newer gens do not. Bind order matters for TXP/HVS/HDMI interactions. Firmware shutdown is best effort and may leave warning-only failures.
- **Study notes:** Read this after `vc4_drv.h` to map objects, then trace `vc4_platform_drm_probe()` -> `vc4_drm_bind()` to understand when each subdriver becomes live.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_drv.h`
- **Purpose:** Central internal header defining VC4 core data structures, generation enum, BO/job/plane/CRTC state, register access macros, helper macros, and cross-file function prototypes.
- **Important symbols/config:** `struct vc4_dev` is the master device state for HVS, V3D, BO cache, purgeable pool, job queues, underrun/load tracking, and private atomic objects. `struct vc4_bo`, `struct vc4_exec_info`, `struct vc4_plane_state`, `struct vc4_crtc_state`, and `struct vc4_encoder` carry most runtime state. `wait_for()` and `__wait_for()` are widely used polling helpers.
- **Dependencies:** DRM atomic/GEM/DMA/MM/debugfs infrastructure, KUnit test-bug hooks in MMIO macros, and UAPI structs from `uapi/drm/vc4_drm.h`.
- **Integration role:** This file is the contract between the VC4 compilation units. It also codifies hardware topology abstractions: HVS channels, encoder types, PV/TXP data, and gen-specific register access via `HVS_READ6`.
- **Risks:** Very high coupling: changes here ripple across nearly all VC4 files. Several fields have delicate ownership/lifetime rules (`usecnt`, `madv`, `bin_bo_used`, `active_perfmon`, `current_dlist/current_hvs_channel` under `irq_lock`).
- **Study notes:** Build a mental map from `vc4_dev` outward. The most useful structs for later reading are `vc4_exec_info` for GPU submission and `vc4_crtc`/`vc4_crtc_state` for display commits.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_dsi.c`
- **Purpose:** Implements DSI host + encoder/bridge support for VC4 DSI0/DSI1, including packet transfer, PHY timing/power sequencing, panel/bridge attachment, IRQ handling, and a BCM2835 DSI1 DMA-register-write workaround.
- **Important symbols/config:** `struct vc4_dsi_variant` captures port number, optional broken-AXI workaround, and debugfs register tables. `vc4_dsi_bridge_pre_enable()` is the core hardware bring-up path: runtime PM, clocks, reset, AFE/PHY timing registers, ULPS exit, DISP configuration. `vc4_dsi_host_transfer()` builds MIPI packets, splits long payloads between command FIFO and pixel FIFO, waits on IRQ-backed completion, and reads back responses.
- **Dependencies:** DRM bridge/MIPI DSI host APIs, runtime PM, three clocks (`escape`, `phy`, `pixel`), DMA engine for the DSI1 workaround, and DT-provided downstream panel/bridge via `drmm_of_get_bridge()`.
- **Integration role:** Bridges the DRM display pipeline to MIPI DSI panels. It registers a MIPI host at probe time, then only joins the DRM component graph after a DSI peripheral attaches. It also exports derived PHY clocks to CPRMAN consumers.
- **Risks:** This is hardware-sequencing-heavy code with many timeouts and port-specific branches. `vc4_dsi_host_attach()` logs unsupported formats/non-video mode but returns `0`, which looks risky because attach can appear successful. IRQ/completion/reset behavior around failed transfers is also delicate.
- **Study notes:** Split the file into three concerns: register/PHY definitions, bridge enable/disable flow, and MIPI command transfer path. The BCM2835 DSI1 DMA-write workaround is an important special case to remember.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_fence.c`
- **Purpose:** Defines the minimal DMA-fence ops for VC4 GPU job completion tracking.
- **Important symbols/config:** `vc4_fence_signaled()` compares `vc4->finished_seqno` against the fence seqno. Driver/timeline names are fixed as `"vc4"` and `"vc4-v3d"`.
- **Dependencies:** `struct vc4_fence` from `vc4_drv.h`, generic DMA-fence API, and the job sequencing maintained in `vc4_gem.c`/IRQ code.
- **Integration role:** These ops back the per-submit fence created in `vc4_queue_submit()`, enabling dma-resv integration and syncobj export.
- **Risks:** Very small surface area, but correctness depends entirely on external updates to `finished_seqno`.
- **Study notes:** Best understood together with `vc4_queue_submit()` and completion handling in `vc4_gem.c`.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_gem.c`
- **Purpose:** Implements gen4 VC4 GPU submission and memory-management control paths: CL submission, BO lookup/usecounting, fence attachment, hangcheck/reset, hang-state capture, wait ioctls, and GEM madvise.
- **Important symbols/config:** `vc4_submit_cl_ioctl()` is the main submission entry: validate flags, power up V3D, resolve BOs, honor input syncobj, build BCL/RCL, reserve BOs, create output fence, and queue the job. `vc4_queue_submit()` creates `struct vc4_fence`, updates dma-resv fences, links the job onto `bin_job_list`, and may kick execution. `vc4_hangcheck_elapsed()` + `vc4_reset_work()` implement progress-based GPU reset.
- **Dependencies:** DRM GEM DMA, `drm_exec` reservation locking, syncobj/fence APIs, V3D register access, shader/CL validation helpers (`vc4_validate_*`, `vc4_get_rcl`), perfmon helpers, and BO/cache helpers from other VC4 units.
- **Integration role:** This is the gen4 render backend behind most VC4-specific ioctls. It ties userspace job ABI (`drm_vc4_submit_cl`, waits, hang-state, madvise) to BO lifetime, V3D scheduling, and synchronization objects.
- **Risks:** High-complexity lifetime management. BO `usecnt`, GEM refs, `unref_list`, `bin_bo_used`, perfmon refs, and power refs all have to unwind correctly across success, validation failure, timeout, and reset. Hang-state capture explicitly warns that BO contents can still change after capture.
- **Study notes:** Read in this order: submission front door (`vc4_submit_cl_ioctl()`), BO lookup/reservation helpers, queueing/fence attach, then hangcheck/reset paths. The file shown only builds the BCL locally; final render CL creation is delegated to `vc4_get_rcl()`.
