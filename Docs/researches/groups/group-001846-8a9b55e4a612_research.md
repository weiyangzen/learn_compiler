## `sources/bpf-next/drivers/gpu/drm/xe/xe_wait_user_fence.c`
- Purpose: implements the `xe_wait_user_fence_ioctl()` userspace wait primitive for polling a 64-bit user memory location until a masked comparison passes, times out, gets interrupted, or an associated exec queue resets.
- Important symbols: `do_compare()` reads `u64` from userspace with `copy_from_user()` and evaluates `DRM_XE_UFENCE_WAIT_OP_*`; `to_jiffies_timeout()` converts relative/absolute nanosecond timeout into scheduler jiffies while preserving “wait forever” semantics via `MAX_SCHEDULE_TIMEOUT`; `VALID_FLAGS` only allows `DRM_XE_UFENCE_WAIT_FLAG_ABSTIME`.
- Dependencies: DRM core (`drm_device`, `drm_file`, `drm_timeout_abs_to_jiffies()`), XE file/device/exec queue helpers, wait queues, `ktime_get()`, and the uAPI struct `drm_xe_wait_user_fence`.
- Integration role: the ioctl validates reserved/padding fields, optional `exec_queue_id`, address alignment, then sleeps on `xe->ufence_wq` until a producer wakes the queue elsewhere in the driver stack.
- Risks: waiting is based on rereading user memory, so invalid or unmapped user pages fail late with `-EFAULT`; relative timeout is destructively updated in-place; `!timeout` path depends on `LNL_FLUSH_WORKQUEUE()` as a last-chance completion mechanism; incorrect wakeup producers elsewhere would cause spurious latency.
- Study notes: the return convention from `do_compare()` is unusual but central: `0` means condition met, `1` means keep waiting, `<0` is fatal. The ioctl also reports remaining relative timeout back to userspace.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_wait_user_fence.h`
- Purpose: public local declaration for the XE user-fence wait ioctl entrypoint.
- Important symbols: `xe_wait_user_fence_ioctl(struct drm_device *dev, void *data, struct drm_file *file)`.
- Dependencies: forward declarations only; implementation lives in `xe_wait_user_fence.c`.
- Integration role: included by ioctl registration code elsewhere in the XE driver.
- Risks: none in this header beyond interface drift if the prototype changes.
- Study notes: very small header, no local types or config.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_wopcm.c`
- Purpose: computes and programs WOPCM (Write Once Protected Content Memory) partitioning for GuC/HuC firmware and reserved hardware context space.
- Important symbols: size constants (`DGFX_WOPCM_SIZE`, `MTL_WOPCM_SIZE`, `WOPCM_RESERVED_SIZE`, `GUC_WOPCM_RESERVED`, `WOPCM_HW_CTX_RESERVED`); `__check_layout()` validates GuC/HuC fit; `__wopcm_regs_locked()` detects BIOS-preprogrammed locked layout; `__wopcm_init_regs()` writes `GUC_WOPCM_SIZE` and `DMA_GUC_WOPCM_OFFSET`; `xe_wopcm_init()` is the main entry.
- Dependencies: GT/MMIO register definitions from `regs/xe_guc_regs.h`, forcewake assertions, firmware size queries from `xe_uc_fw_*`, DRM logging, and platform info in `xe_device`.
- Integration role: runs before uC firmware upload; partitions total WOPCM, optionally respects prelocked BIOS values, and persists chosen GuC base/size into `struct xe_wopcm`.
- Risks: hardcoded platform sizes are marked `FIXME`; `max_wopcm_size()` is explicitly noted as giving overall maximum, not per-GT size; programming is write-once/locked hardware state, so miscalculation is costly; locked-register path trusts firmware sizes against a coarser max-size check.
- Study notes: layout math is conservative and alignment-sensitive. The function requires GuC FW size to be nonzero and forcewake held; error injection is enabled for probe-path testing via `ALLOW_ERROR_INJECTION`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_wopcm.h`
- Purpose: exports the WOPCM init/size API.
- Important symbols: `xe_wopcm_init()` and `xe_wopcm_size()`.
- Dependencies: includes `xe_wopcm_types.h` for `struct xe_wopcm`.
- Integration role: lets other XE subsystems initialize WOPCM and query nominal platform size.
- Risks: thin API only; behavioral complexity is entirely in the `.c` file.
- Study notes: `xe_wopcm_size()` is part of the public local interface because size policy is platform-specific.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_wopcm_types.h`
- Purpose: defines the persistent WOPCM layout data structure.
- Important symbols: `struct xe_wopcm` with total `size` and nested `guc.base`/`guc.size`.
- Dependencies: only `linux/types.h`.
- Integration role: shared state embedded in GT/uC structures and filled by `xe_wopcm_init()`.
- Risks: only tracks the GuC region explicitly; HuC placement is implicit in layout math, not stored here.
- Study notes: comments make the offsets/base semantics explicit: `guc.base` is relative to WOPCM base.

## `sources/bpf-next/drivers/gpu/drm/xen/Kconfig`
- Purpose: Kconfig for the Xen para-virtualized DRM frontend.
- Important symbols/config: hidden `DRM_XEN` bool; user-facing `DRM_XEN_FRONTEND` tristate with dependencies on `XEN && DRM`, and selects for KMS helper, videomode helpers, XenBus frontend, and page-directory shared-buffer support.
- Dependencies: Xen guest support and DRM core.
- Integration role: gates compilation of the Xen frontend driver objects and required helper subsystems.
- Risks: selected helpers imply strong coupling to XenBus shared-memory transport; no backend option appears here because this subtree is frontend-only.
- Study notes: the help text is narrow: this is specifically a guest OS frontend driver.

## `sources/bpf-next/drivers/gpu/drm/xen/Makefile`
- Purpose: build rules for the Xen DRM frontend module.
- Important symbols/config: `drm_xen_front-objs` lists core, KMS, connector, event-channel, config, and GEM pieces; built when `CONFIG_DRM_XEN_FRONTEND` is enabled.
- Dependencies: matches the source split in this directory.
- Integration role: aggregates all frontend implementation files into `drm_xen_front.o`.
- Risks: object ordering matters only insofar as symbol resolution and init sections are conventional; no optional subfeatures are split out here.
- Study notes: clean single-module composition.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front.c`
- Purpose: main Xen PV DRM frontend driver: XenBus lifecycle, backend RPC request construction, shared display buffer management, dumb buffer creation, and DRM device registration.
- Important symbols: `struct xen_drm_front_dbuf` tracks backend buffer cookies and shared-buffer state; `be_prepare_req()/be_stream_do_io()/be_stream_wait_io()` wrap request ring I/O; exported frontend ops include `xen_drm_front_mode_set()`, `xen_drm_front_dbuf_create()`, `xen_drm_front_fb_attach()`, `xen_drm_front_page_flip()`, and `xen_drm_front_gem_object_free()`.
- Dependencies: DRM GEM/KMS helpers, XenBus state machine, Xen shared page-directory buffer API, event-channel helpers, frontend config/KMS/GEM modules, and Xen display interface ABI (`xen/interface/io/displif.h`).
- Integration role: translates DRM object lifecycle into backend protocol messages, owns frontend `dbuf_list`, and binds/unbinds the DRM device in response to XenBus backend state transitions.
- Risks: list operations on `dbuf_list` are not visibly protected by a dedicated lock; backend-allocated buffers intentionally leak reclaimability if guest dies, matching the header warning; dumb buffer creation is multi-stage and must unwind backend/GEM state carefully; backend disconnect/reconnect paths are stateful and timing-sensitive.
- Study notes: `xen_drv_remove()` contains an explicit XenBus polling workaround because normal `.otherend_changed` notifications stop during removal. The driver assumes request serialization per event channel with `req_io_lock`.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front.h`
- Purpose: shared frontend types and API declarations for the Xen PV DRM driver.
- Important symbols: `XEN_DRM_FRONT_WAIT_BACK_MS`; `struct xen_drm_front_info`, `struct xen_drm_front_drm_pipeline`, `struct xen_drm_front_drm_info`; cookie helpers that cast framebuffer/GEM object pointers to `u64`.
- Dependencies: DRM connector/simple-pipe types, Xen config header, and forward declarations for DRM/GEM types.
- Integration role: central contract between core, KMS, GEM, event-channel, and config files.
- Risks: cookies are raw pointer values cast to `u64`, so the protocol assumes guest-local pointer identity is stable enough for bookkeeping and never exposed as dereferenceable data to the backend.
- Study notes: file-level docs summarize two operating modes: frontend-allocated buffers vs backend-allocated buffers, with explicit security/resource caveats.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_cfg.c`
- Purpose: reads XenStore configuration describing backend buffer allocation mode and connector resolutions.
- Important symbols: `cfg_connector()` parses `<path>/<index>/resolution`; `xen_drm_front_cfg_card()` iterates up to `XEN_DRM_FRONT_MAX_CRTCS`, sets `cfg->be_alloc`, and counts valid connectors.
- Dependencies: XenBus read/scanf helpers, display interface field names, and frontend info/config structs.
- Integration role: early configuration stage before event channels and DRM/KMS initialization.
- Risks: connector discovery stops on first parse failure, so sparse connector numbering is not supported here; invalid or missing resolution zeros fields and returns `-EINVAL`.
- Study notes: no mode negotiation exists here, only one fixed resolution per connector sourced from XenStore.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_cfg.h`
- Purpose: defines Xen frontend configuration structures.
- Important symbols: `XEN_DRM_FRONT_MAX_CRTCS`, `struct xen_drm_front_cfg_connector`, `struct xen_drm_front_cfg`.
- Dependencies: `linux/types.h`.
- Integration role: stores parsed XenStore connector geometry and whether dumb buffers are backend-allocated.
- Risks: fixed maximum of four CRTCs/connectors.
- Study notes: `front_info` is embedded back into the config struct, so config carries both parsed data and context.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_conn.c`
- Purpose: DRM connector implementation for Xen virtual outputs.
- Important symbols: `plane_formats[]` enumerates supported scanout formats; `connector_detect()` uses `pipeline->conn_connected`; `connector_get_modes()` synthesizes a single preferred mode from configured width/height at fixed 60 Hz; `xen_drm_front_conn_init()` initializes a virtual connector.
- Dependencies: DRM connector/probe helpers, videomode conversion, pipeline type from the frontend header.
- Integration role: exposes backend-configured virtual displays into DRM mode probing.
- Risks: mode generation uses a mostly zeroed `struct videomode`, so porch/sync values remain zero and pixel clock is a simplified `width*height*60`; only one mode is ever exposed.
- Study notes: hotplug behavior is logical only; there is no EDID path in this frontend.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_conn.h`
- Purpose: connector helper declarations.
- Important symbols: `xen_drm_front_conn_init()` and `xen_drm_front_conn_get_formats()`.
- Dependencies: forward declarations only.
- Integration role: used by KMS init to create connectors and populate plane formats.
- Risks: none beyond interface drift.
- Study notes: header is minimal and mirrors the implementation split.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_evtchnl.c`
- Purpose: allocates Xen rings/event channels, publishes them in XenStore, handles request responses and asynchronous frame-done events, and tears channels down.
- Important symbols: `evtchnl_interrupt_ctrl()` completes synchronous RPCs by matching `resp->id` to `evtchnl->evt_id`; `evtchnl_interrupt_evt()` processes incoming `XENDISPL_EVT_PG_FLIP`; `evtchnl_alloc()/evtchnl_free()` manage rings, ports, IRQ bindings; `xen_drm_front_evtchnl_flush()` pushes request ring entries.
- Dependencies: XenBus ring/event APIs, grant tables, Xen display ABI ring structs, frontend KMS callback `xen_drm_front_on_frame_done()`.
- Integration role: transport layer for all backend communication and page-flip completion signaling.
- Risks: both request-response matching and event sequencing rely on 16-bit IDs (`evt_id`, `evt_next_id`), so wraparound behavior matters under long sessions; response handler ignores unmatched IDs rather than erroring; teardown forces pending request waiters to `-EIO`.
- Study notes: publication uses a XenBus transaction over per-connector nodes. `GENERIC_OP_EVT_CHNL` consumers reuse connector 0’s request channel for non-connector-specific operations.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_evtchnl.h`
- Purpose: declares event-channel state, ring types, and transport APIs.
- Important symbols: `GENERIC_OP_EVT_CHNL`, enums for channel state/type, `struct xen_drm_front_evtchnl`, `struct xen_drm_front_evtchnl_pair`, and create/publish/flush/free APIs.
- Dependencies: Xen ring/display ABI headers, Linux completion/type headers.
- Integration role: shared transport contract across frontend core and interrupt code.
- Risks: a single `u16 evt_id/evt_next_id` pair multiplexes either request IDs or event IDs depending on channel type, which is compact but easy to misuse.
- Study notes: request channels own a completion and a mutex serializer; event channels only own an event page.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_gem.c`
- Purpose: Xen-specific GEM object implementation, including locally allocated buffers, backend-allocated ballooned pages, PRIME import, mmap/vmap helpers, and SG table export.
- Important symbols: `struct xen_gem_object` adds page array, backend-allocation flag, and imported SG table; `gem_create()` branches on `cfg.be_alloc`; `xen_drm_front_gem_import_sg_table()` converts SG to page array and publishes a backend display buffer; `xen_drm_front_gem_object_mmap()` maps backing pages with Xen-friendly attributes.
- Dependencies: DRM GEM/PRIME helpers, Xen balloon allocator, frontend backend-buffer creation API, Linux VM APIs.
- Integration role: bridges DRM memory objects to Xen-shared display buffers used by the backend.
- Risks: some error paths in PRIME import return `ERR_PTR` without obvious local cleanup of already-initialized GEM/page allocations; mmap comment notes a FIXME that a fault handler should not be necessary once all pages are inserted; backend-allocated buffers depend on grant-mapped balloon pages.
- Study notes: backend-allocated mode allocates only page pointer storage plus unpopulated Xen pages, not actual backing memory from the guest.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_gem.h`
- Purpose: GEM helper declarations for the Xen frontend.
- Important symbols: create/import/get-pages/get-sg-table/free/vmap/vunmap APIs.
- Dependencies: forward declarations for DRM, DMA-BUF, SG, and `iosys_map`.
- Integration role: shared by frontend core and DRM driver hooks.
- Risks: none in the header.
- Study notes: the API surface makes PRIME support first-class.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_kms.c`
- Purpose: DRM/KMS glue for the Xen frontend: framebuffer attach/detach, simple display pipe callbacks, page-flip completion, mode config, and pipeline initialization.
- Important symbols: `fb_create()` attaches backend framebuffer metadata after creating a GEM FB; `display_enable()/display_disable()` send backend set-config requests; `display_update()` caches pending vblank events and optionally sends page-flip RPCs; `xen_drm_front_kms_on_frame_done()` releases pending events from interrupt context.
- Dependencies: DRM atomic/simple-pipe/framebuffer helpers, frontend connector/core APIs.
- Integration role: presents Xen virtual outputs as DRM simple display pipes and maps backend frame-done events to DRM vblank events.
- Risks: timeout fallback via `pflip_to_worker` will release pending events even if backend frame completion is lost, preventing userspace hangs but hiding backend failure; `fb_cookie` parameter in `xen_drm_front_kms_on_frame_done()` is unused here; vblank is emulated by driver logic rather than true hardware timing.
- Study notes: `display_check()` forces `crtc_state->no_vblank = false` specifically to stop generic helpers from faking vblank events.

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_kms.h`
- Purpose: KMS init/fini and frame-done callback declarations.
- Important symbols: `xen_drm_front_kms_init()`, `xen_drm_front_kms_fini()`, `xen_drm_front_kms_on_frame_done()`.
- Dependencies: forward declarations only.
- Integration role: isolates KMS-specific entrypoints from frontend core/event code.
- Risks: none in the header.
- Study notes: small boundary header.

## `sources/bpf-next/drivers/gpu/drm/xlnx/Kconfig`
- Purpose: Kconfig for the Xilinx ZynqMP DisplayPort subsystem and optional audio support.
- Important symbols/config: `DRM_ZYNQMP_DPSUB` depends on clocks, DRM, OF, DMA, PHY, and DPDMA; selects bridge/DP/GEM/KMS helpers. `DRM_ZYNQMP_DPSUB_AUDIO` depends on ALSA SoC and ties module/built-in compatibility.
- Dependencies: Xilinx DPDMA and PHY infrastructure plus DRM core helpers.
- Integration role: controls build of the subsystem driver and whether DP audio code is included.
- Risks: audio Kconfig must match module linkage constraints (`SND_SOC=y || DRM_ZYNQMP_DPSUB=m`).
- Study notes: selects `DRM_CLIENT_SELECTION`, implying fbdev/client setup support from DRM helpers.

## `sources/bpf-next/drivers/gpu/drm/xlnx/Makefile`
- Purpose: build rules for the ZynqMP DP subsystem.
- Important symbols/config: core objects are `zynqmp_disp.o`, `zynqmp_dpsub.o`, `zynqmp_dp.o`, `zynqmp_kms.o`; `zynqmp_dp_audio.o` is added only if `CONFIG_DRM_ZYNQMP_DPSUB_AUDIO`.
- Dependencies: mirrors the split between display controller, DP bridge, top-level subsystem, KMS, and audio.
- Integration role: assembles the subsystem into `zynqmp-dpsub.o`.
- Risks: none obvious.
- Study notes: audio is the only optional code path in this Makefile subset.

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_disp.c`
- Purpose: implements the ZynqMP display controller half of the subsystem: AV buffer manager, blender, layer format tables, DMA setup, live-vs-memory input handling, and display controller probe/remove.
- Important symbols: `struct zynqmp_disp_format` and large static format tables (`avbuf_vid_fmts`, `avbuf_gfx_fmts`, `avbuf_live_fmts`); AVBUF helpers configure format, clocks, channels, audio/video enable; blender helpers manage output format, CSC, background color, and global alpha; layer helpers manage format selection, DMA descriptors, enable/disable, and DMA channel allocation.
- Dependencies: DRM format helpers, DMAengine/Xilinx DPDMA, media bus formats, subsystem struct `zynqmp_dpsub`, register definitions in `zynqmp_disp_regs.h`.
- Integration role: owns memory/live input formatting and DMA programming underneath both the DRM KMS path and the live-input bridge path.
- Risks: live and non-live modes are assumed globally per subsystem, with explicit “hybrid mode not supported”; `zynqmp_disp_layer_update()` derives stride gaps directly from framebuffer pitches and no clipping/scaling exists; format tables and CSC matrices are hardcoded; `dmaengine_slave_config()` return value is ignored.
- Study notes: useful anchor points are `zynqmp_disp_create_layers()` for capability setup and `zynqmp_disp_layer_update()` for per-frame DMA programming. Only non-live DPDMA input and DP output are implemented in this visible file.

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_disp.h`
- Purpose: public local API for the display controller layer.
- Important symbols: max dimensions and DMA addressing limit, `enum zynqmp_dpsub_layer_id`, enable/disable/clock/layer format/update/probe/remove APIs.
- Dependencies: forward declarations for DRM format/plane state and subsystem structs.
- Integration role: shared API between DP bridge code, KMS code, and subsystem probe logic.
- Risks: max width/height values are policy constants exposed here.
- Study notes: `ZYNQMP_DISP_MAX_DMA_BIT` documents a 44-bit DPDMA addressing constraint used at probe time.

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_disp_regs.h`
- Purpose: register map and bitfield definitions for the ZynqMP display controller, blender, AV buffer manager, and audio mixer blocks.
- Important symbols: blender CSC/output/layer control registers; AV buffer format/channel/output/clock/reset/scaling registers; audio mixer/channel status/reset registers.
- Dependencies: only `linux/bits.h`.
- Integration role: central ABI for MMIO programming in `zynqmp_disp.c` and audio code.
- Risks: this is hardware ABI surface; wrong constants would corrupt low-level behavior. There is a probable typo preserved from hardware naming in macros like `ZYNQMP_DISP_AV_BUF_LIVD_*`.
- Study notes: format constants encode both non-live memory formats and live bus formats, so this header is key for understanding the translation tables.

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dp.c`
- Purpose: full DisplayPort transmitter/bridge implementation: PHY/reset handling, AUX transactions, link configuration and training, bridge callbacks, live-layer handoff, debugfs test controls, audio N/M programming, IRQ/HPD/vblank handling, and probe/remove.
- Important symbols: `struct zynqmp_dp` centralizes AUX, bridge, work items, link/test state, PHYs, and current mode; link training pipeline is `zynqmp_dp_mode_configure()` -> `zynqmp_dp_setup()` -> `zynqmp_dp_link_train_cr()`/`_ce()` -> `zynqmp_dp_train_loop()`; AUX transport is `zynqmp_dp_aux_cmd_submit()`/`zynqmp_dp_aux_transfer()`; bridge ops implement detect, EDID read, mode validation, atomic enable/disable/check, and bus-format negotiation.
- Dependencies: DRM DP helpers, DRM bridge/atomic APIs, PHY/reset/clock/runtime PM infrastructure, the display-controller API, and subsystem/KMS hooks.
- Integration role: acts as the sink-facing DRM bridge and the interrupt/AUX owner for the whole subsystem, coordinating live-input setup and KMS scanout output.
- Risks: AUX submit waits only 2 ms per transaction and retries in software; IRQ handler checks `status` bits using `ZYNQMP_DP_INTERRUPT_SIGNAL_STATE_REPLY` and `_REPLY_TIMEOUT` names against interrupt status, which warrants careful review because the symbolic families differ; hotplug/link retraining is asynchronous and mutex-protected but state-heavy; mode-adjust logic mutates horizontal totals to satisfy hardware backporch minimum.
- Study notes: this file mixes several layers of responsibility. For code study, follow probe/init, then bridge atomic enable, then IRQ/AUX paths. Debugfs test mode exposes direct lane/rate/swing/preemphasis control and can reprogram live links.

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dp.h`
- Purpose: exported DP controller API for subsystem peers.
- Important symbols: vblank enable/disable, probe/remove, and audio control helpers.
- Dependencies: forward declarations only.
- Integration role: consumed by KMS, audio, and subsystem top-level code.
- Risks: thin API only.
- Study notes: audio helpers intentionally live behind the DP block because audio clocks/N/M values depend on current link mode.

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dp_audio.c`
- Purpose: optional ALSA SoC audio frontend for DP audio, creating CPU DAI, DMAengine PCMs, a sound card, and programming DP/audio mixer registers during stream startup/shutdown.
- Important symbols: `struct zynqmp_dpsub_audio` stores MMIO base, card/link definitions, stream-enable state, sample rate, and cached volumes; `dp_dai_hw_params()` sets audio clock, mixer volumes, IEC958 channel status, DP audio channels, and enables runtime PM + audio; `dp_dai_hw_free()` tears audio down when the last stream stops.
- Dependencies: ALSA core/SoC/DMAengine PCM APIs, subsystem clock/runtime PM/DP helpers, audio register definitions.
- Integration role: adds monitor playback capability on top of the display subsystem when audio clocks and DMA channels exist.
- Risks: only 44.1 kHz and 48 kHz stereo `S16_LE` are accepted; reset is commented out as non-working; stream-rate changes are blocked while any stream is active; there is an explicit drvdata “hack” around `devm_snd_soc_register_card()`.
- Study notes: volume controls are virtualized through component `.read/.write` callbacks because both channels share one hardware register and the hardware may be disabled when userspace updates controls.

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dpsub.c`
- Purpose: top-level platform driver for the ZynqMP DP subsystem, handling clocks, DT port parsing, power management, probe/remove/shutdown sequencing, and composition of DP, display, DRM, and audio submodules.
- Important symbols: `zynqmp_dpsub_init_clocks()` selects PS vs PL video/audio clocks; `zynqmp_dpsub_parse_dt()` computes connected port bitmap and chooses DMA vs live mode; `zynqmp_dpsub_probe()` sequences `zynqmp_dp_probe()` before `zynqmp_disp_probe()`, bridge registration, DRM init, and optional audio init.
- Dependencies: platform/OF/runtime PM/DRM bridge helpers plus all local subsystem modules.
- Integration role: orchestration layer that owns `struct zynqmp_dpsub` and determines global operating mode.
- Risks: backward-compat DT fallback treats missing `ports` as DP-output-only + DMA-enabled; only one live video input is supported and live audio/output-to-PL are ignored with warnings; cleanup ownership depends on whether `dpsub->drm` was created, which makes error paths nontrivial.
- Study notes: DT connectivity directly determines whether the display controller runs in live mode or memory/DMA mode.

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dpsub.h`
- Purpose: central subsystem type declarations and audio stubs.
- Important symbols: `enum zynqmp_dpsub_port`, `enum zynqmp_dpsub_format`, and `struct zynqmp_dpsub` containing clocks, connectivity, bridge, display, layers, DP, DMA alignment, and audio.
- Dependencies: `linux/types.h`.
- Integration role: shared state passed through all Xilinx DP subsystem source files.
- Risks: many cross-module invariants live in this struct, especially `dma_enabled`, `connected_ports`, and ownership of `drm`.
- Study notes: `CONFIG_DRM_ZYNQMP_DPSUB_AUDIO` controls whether real audio init/uninit functions exist or inline no-ops are used.

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_kms.c`
- Purpose: DRM/KMS implementation for the memory/DMA mode of ZynqMP DPSUB: planes, CRTC, encoder/bridge hookup, dumb buffer constraints, framebuffer pitch alignment, vblank handling, and DRM device registration.
- Important symbols: plane helpers call into `zynqmp_disp_layer_*`; graphics layer is primary and video layer overlay; CRTC enable programs pixel clock and enables the display block; `zynqmp_dpsub_drm_handle_vblank()` forwards DP vblank IRQs into DRM; `zynqmp_dpsub_dumb_create()` and `zynqmp_dpsub_fb_create()` enforce DMA alignment.
- Dependencies: DRM atomic/helpers/fbdev DMA/GEM DMA/bridge connector APIs, clocks/runtime PM, and the display/DP/subsystem APIs.
- Integration role: exposes the DPSUB as a standard DRM device when running from memory-backed layers rather than purely live bridge input.
- Risks: plane update always re-enables the layer after DMA update; CRTC disable manually disables the primary plane path if present; DRM cleanup relies on drmm-managed lifetime plus explicit unplug/shutdown/encoder cleanup; pitch alignment is silently adjusted in framebuffer creation.
- Study notes: the KMS path is skipped entirely in live-input-only mode. `drm_client_setup_with_fourcc(drm, DRM_FORMAT_RGB888)` seeds fbdev emulation.

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_kms.h`
- Purpose: declares DRM/KMS wrapper type and entrypoints for the DPSUB DRM device.
- Important symbols: `struct zynqmp_dpsub_drm` with embedded `drm_device`, planes, CRTC, and encoder; init/cleanup/vblank handler prototypes.
- Dependencies: DRM core types and `zynqmp_dpsub.h`.
- Integration role: bridges subsystem-private state with the DRM device object.
- Risks: embedded `drm_device` means lifecycle is tied closely to drmm-managed allocation in `zynqmp_dpsub_drm_init()`.
- Study notes: the wrapper exists only when DMA/KMS mode is enabled.

## `sources/bpf-next/drivers/gpu/host1x/Kconfig`
- Purpose: Kconfig for NVIDIA Tegra host1x infrastructure and optional security firewall.
- Important symbols/config: `TEGRA_HOST1X_CONTEXT_BUS` hidden bool; `TEGRA_HOST1X` tristate selects DMA shared buffer, host1x context bus, and IOVA; optional `TEGRA_HOST1X_FIREWALL` defaults `y`.
- Dependencies: Tegra architecture or compile-test plus IOMMU/DMA-BUF helpers.
- Integration role: enables the host1x core bus and related object files.
- Risks: firewall defaults on, so downstream code may assume protected command streams.
- Study notes: host1x is positioned as both DMA engine and sync infrastructure for Tegra graphics/media clients.

## `sources/bpf-next/drivers/gpu/host1x/Makefile`
- Purpose: build composition for host1x core and optional context support.
- Important symbols/config: always builds bus/syncpt/dev/intr/cdma/channel/job/debug/mipi/fence and multiple hardware backends; adds `context.o` if `CONFIG_IOMMU_API`; builds `context_bus.o` for `CONFIG_TEGRA_HOST1X_CONTEXT_BUS`.
- Dependencies: SoC-specific host1x hardware generation files under `hw/`.
- Integration role: assembles the host1x infrastructure module(s).
- Risks: hardware support is split per host1x generation; missing config may omit context management features.
- Study notes: `host1x.o` is the main core object, while `context_bus.o` is a separate object keyed by the hidden context-bus config.

## `sources/bpf-next/drivers/gpu/host1x/bus.c`
- Purpose: implements the host1x logical bus: driver/device/client registration, DT subdevice discovery, composite logical device assembly, client init/exit sequencing, PM reference chaining, and BO pin/unpin cache management.
- Important symbols: global lists and mutexes for `clients`, `drivers`, and `devices`; `struct host1x_subdev` binds DT node to client; `host1x_device_add()/del()` create logical devices from a host1x controller plus `host1x_driver` subdevice matches; exported APIs include `host1x_register()`, `host1x_driver_register_full()`, `__host1x_client_register()`, `host1x_device_init()/exit()`, `host1x_client_suspend()/resume()`, and `host1x_bo_pin()/unpin()`.
- Dependencies: Linux device model, OF matching, debugfs, DMA parameters, host1x public structs/BO cache helpers, and `dev.h`/`bus.h` local infrastructure.
- Integration role: this is the composition layer that turns multiple OF-described engine clients into one logical host1x device per subsystem driver, then binds host1x-specific drivers to those logical devices.
- Risks: lots of list/mutex choreography across global and per-device lists; some recursive DT-add error paths contain `/* XXX cleanup? */`; `host1x_client_suspend()` decrements `usecount` before recursing to parent, so correctness depends on callers balancing resume/suspend; BO cache unpin removes mappings from both cache and BO lists only at final `kref` drop.
- Study notes: two levels of registration exist: physical host1x controllers register with `host1x_register()`, while subsystem drivers register with `host1x_driver_register_full()`. Debugfs `devices` output is a good runtime view of composite device/subdevice state.
