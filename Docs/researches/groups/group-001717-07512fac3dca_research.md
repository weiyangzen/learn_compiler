## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_kms.c`
- Purpose: top-level MDP5 KMS bring-up, resource construction, modeset wiring, runtime PM hooks, and platform-driver probe/remove for Qualcomm MSM display.
- Important symbols: `mdp5_hw_init()` clears `REG_MDP5_DISP_INTF_SEL` and resets CTL; global atomic private-object helpers (`mdp5_get_global_state()`, duplicate/create/destroy/print); commit hooks (`mdp5_prepare_commit()`, `mdp5_wait_flush()`, `mdp5_complete_commit()`); `modeset_init()` builds encoders, planes, CRTCs; `mdp5_init()` constructs config/SMP/CTL/pipes/mixers/interfaces; `mdp5_dev_probe()` maps MMIO, clocks, IRQ, interconnect.
- Dependencies: DRM atomic/private object APIs, runtime PM, msm KMS/MMU/GPUVM helpers, mdp5 config/CTL/SMP/plane/crtc/encoder modules, DSI/HDMI subdrivers, interconnect and clock frameworks.
- Integration role: central assembly point between hardware description (`mdp5_cfg`), DRM objects, runtime power, IOMMU VM setup, and external display blocks.
- Risks: `mdp5_flush_commit()` is still `TODO`; enable/disable clock paths ignore individual `clk_prepare_enable()` failures; comments note undocumented “golden” register writes are omitted; several flows assume bootloader/hardware state is sane before Linux takes over.
- Study notes: interface-to-DSI mapping is derived from hardware config ordering, not a fixed numbering; modeset resource count is bounded by encoder count and mixer count; runtime suspend/resume just gates clocks via `mdp5_enable()`/`mdp5_disable()`.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_kms.h`
- Purpose: shared MDP5 KMS types, state containers, register accessors, IRQ/plane/CRTC/encoder prototypes, and small hardware mapping helpers.
- Important symbols: `struct mdp5_kms`, `struct mdp5_global_state`, `struct mdp5_plane_state`, `struct mdp5_crtc_state`, `struct mdp5_interface`, `struct mdp5_encoder`; inline helpers `mdp5_write()`, `mdp5_read()`, `intf2vblank()`, `lm2ppdone()`, `pipe2nclients()`.
- Dependencies: `msm_kms`, `mdp_kms`, generated XML register headers, config/pipe/mixer/CTL/SMP headers, DRM private object/atomic types.
- Integration role: the internal ABI for the whole MDP5 subtree; it defines how atomic DRM state carries hardware assignments and how other modules reach MMIO and IRQ mask metadata.
- Risks: `mdp5_write/read` hard-warn if `enable_count <= 0`, so any missed power sequencing becomes noisy; array sizes (`hwmixers[8]`, `intfs[5]`) are fixed by assumed hardware bounds.
- Study notes: `glob_state` is explicitly the cross-object allocator state for shared hardware; command-mode DSI vblank is modeled as ping-pong read-pointer IRQ rather than INTF VSYNC.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_mixer.c`
- Purpose: layer-mixer allocation/release logic for CRTCs and mixer object construction.
- Important symbols: `lm_right_pair[]` encodes source-split-capable LM pairs; `mdp5_mixer_assign()` selects a free mixer meeting capability requirements and optionally a right-side partner; `mdp5_mixer_release()` clears ownership; `mdp5_mixer_init()` builds static mixer descriptors.
- Dependencies: global atomic state via `mdp5_get_global_state()`, mixer state tables in `mdp5_global_state`, DRM CRTC identity, hardware config `mdp5_lm_instance`.
- Integration role: assigns scarce LM hardware during atomic check so CRTCs can later program pipeline topology and flush masks correctly.
- Risks: pairing knowledge is hard-coded to two combinations; `get_right_pair_idx()` can return `-EINVAL` if config/hardware pairing diverges from the table; allocator prefers pairable mixers, which is pragmatic but not globally optimal.
- Study notes: ownership is tracked per mixer index, not by LM ID directly; the allocator tolerates reusing the same mixer for the same CRTC across atomic updates.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_mixer.h`
- Purpose: mixer object/state definitions and allocator prototypes.
- Important symbols: `struct mdp5_hw_mixer` stores LM id, caps, ping-pong and DSPP binding, plus `flush_mask`; `struct mdp5_hw_mixer_state` maps mixer slots to owning CRTCs.
- Dependencies: DRM CRTC type and `mdp5_lm_instance` config records.
- Integration role: lightweight shared contract between mixer allocation, CRTC setup, and commit-flush code.
- Risks: fixed state array size of 8 assumes maximum LM count fits; no per-mixer locking because synchronization is expected through atomic state.
- Study notes: `flush_mask` is precomputed at init time, so later commit code can OR masks without inspecting config.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_pipe.c`
- Purpose: hardware source-pipe allocation/release and descriptor construction for planes.
- Important symbols: `mdp5_pipe_assign()` selects free SSPPs based on caps, old/new state visibility, cursor-only constraints, optional right-pipe pairing, and SMP block allocation; `mdp5_pipe_release()` frees ownership and SMP; `mdp5_pipe_init()` creates immutable pipe descriptors.
- Dependencies: global atomic state, plane type, SMP allocator, pipe capability bits from `mdp_kms.h`.
- Integration role: core resource allocator used by plane atomic-check to bind DRM planes to physical fetch pipes.
- Risks: right-pipe pairing is derived by searching later pipes with identical caps and higher priority ordering, which is heuristic rather than explicit topology; allocator blocks immediate reuse of pipes released in the same update because old state is still considered live.
- Study notes: SMP allocation is mutually exclusive with dual-pipe assignment (`WARN_ON(r_hwpipe)`); best-fit scoring minimizes extra capability bits, which helps keep more capable pipes available.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_pipe.h`
- Purpose: SSPP object/state definitions and allocator prototypes.
- Important symbols: `SSPP_MAX`, `struct mdp5_hw_pipe`, `struct mdp5_hw_pipe_state`, `mdp5_pipe_assign()`, `mdp5_pipe_release()`, `mdp5_pipe_init()`.
- Dependencies: generated pipe enum `mdp5_pipe`, DRM plane type.
- Integration role: shared type layer for pipe assignment, plane programming, and SMP accounting.
- Risks: `SSPP_MAX` is a local workaround because the generated XML header lacks it; if the enum grows, this header must stay in sync.
- Study notes: `blkcfg` caches per-plane SMP block counts on the pipe object after assignment, which the plane checker uses to detect reallocations.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_plane.c`
- Purpose: DRM plane implementation for MDP5, including atomic state management, resource assignment checks, async-update fast path, and pipe register programming.
- Important symbols: plane properties install rotation/alpha/blend/zpos; `mdp5_plane_atomic_check_with_state()` computes caps, validates scaling bounds, decides dual-pipe source split, calculates SMP `blkcfg`, and reassigns pipes; `mdp5_plane_mode_set()` computes scaling, pixel extension, flips, CSC, and programs one or two SSPPs via `mdp5_hwpipe_mode_set()`; async helpers only allow position changes with existing pipe allocation.
- Dependencies: DRM plane helpers, framebuffer GEM helpers, `msm_framebuffer_*`, format metadata, pipe allocator, SMP calculator, default CSC config from `mdp_format.c`, CRTC pipeline/CTL helpers.
- Integration role: converts DRM plane state into actual MDP5 pipe programming and flush masks; it is the main consumer of pipe/SMP/global allocator state.
- Risks: pixel extension logic is intentionally simplistic and assumes single-pipe bilinear/upscale and PCMN/downscale behavior; `src_img_w/h = min(fb->width/height, src_w/h)` may hide oversized source windows rather than hard-failing here; async path is strict and falls back easily.
- Study notes: YUV formats force `SCALE` and `CSC` capability requirements even without geometric scaling; dual-pipe source split is width-halving only, with symmetric left/right programming and no asymmetric split handling.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_smp.c`
- Purpose: manage the Shared Memory Pool (SMP/MMB blocks) used by scanout clients on capable MDP5 hardware.
- Important symbols: `struct mdp5_smp` caches block sizing and register images; `mdp5_smp_calculate()` derives per-plane block requirements from format/width; `mdp5_smp_assign()` and `mdp5_smp_release()` manipulate per-client bitmaps; `mdp5_smp_prepare_commit()` writes non-double-buffered alloc/FIFO state for new assignments; `mdp5_smp_complete_commit()` finishes release-side cleanup after scanout completes; `mdp5_smp_dump()` exposes current usage.
- Dependencies: format metadata, global state bitmaps, MDP5 register definitions, pipe-to-client mapping from config, DRM printer/debug infrastructure.
- Integration role: bridges atomic resource planning and MMIO programming for a shared buffering pool that cannot be safely updated in a single phase.
- Risks: `pipe2client()` references global `mdp5_cfg->smp.clients[pipe]`, so correctness depends on external config being globally consistent; `write_smp_alloc_regs()` computes `num_regs = blk_cnt / 3 + 1`, which is slightly conservative and assumes register packing; non-double-buffered hardware means ordering bugs would corrupt active scanout.
- Study notes: reserved MMBs are subtracted from dynamic requests rather than represented as reusable allocation; FIFO thresholds are set to quarter/half/three-quarter of assigned entries.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_smp.h`
- Purpose: public SMP state definitions and API surface.
- Important symbols: `struct mdp5_smp_state` contains global usage bitmap, per-client bitmaps, and `assigned`/`released` pipe masks for two-phase commit handling.
- Dependencies: `mdp5_smp_state_t`, `MAX_CLIENTS`, DRM printer, `mdp5_smp_block` config.
- Integration role: atomic-state payload shared by plane assignment and commit hooks.
- Risks: `assigned`/`released` are `unsigned long`, so supported pipe count is implicitly bounded by machine word width.
- Study notes: header comments explain the most important semantic: SMP register updates must split between prepare and complete because hardware state is not double-buffered.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_format.c`
- Purpose: define MDP pixel-format descriptors and default CSC matrices, then resolve DRM fourcc/modifier pairs to hardware-specific `msm_format` records.
- Important symbols: `csc_convert[]` for RGB/YUV transforms; macro families create many `msm_format` table entries; `mdp_formats[]` covers linear RGB/YUV and `mdp_formats_ubwc[]` covers compressed UBWC layouts; `mdp_get_format()` selects table by modifier and finds matching fourcc; `mdp_get_default_csc_cfg()` returns default matrices.
- Dependencies: DRM format/modifier constants, `msm_format` definition from `mdp_format.h`, MDP XML enums for fetch/chroma/BPC constants.
- Integration role: canonical format metadata source used by plane programming, SMP calculation, scanout addressing, and CSC decisions.
- Risks: tables are hand-authored and hardware-specific; unsupported modifiers fail hard; UBWC entries deliberately alias some ARGB/XRGB formats onto ABGR-native hardware ordering, so callers must trust the table rather than infer channel layout from fourcc alone.
- Study notes: `num_planes` includes metadata planes for UBWC formats; P010 is modeled as “loose” linear or UBWC with `MSM_FORMAT_FLAG_DX` to capture unpack alignment quirks.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_format.h`
- Purpose: declare `msm_format` and format-flag helpers shared across MSM display code.
- Important symbols: `enum msm_format_flags`, component-order constants `C0_G_Y`..`C3_ALPHA`, `struct msm_format`, and macros `MSM_FORMAT_IS_YUV/DX/LINEAR/TILE/UBWC`.
- Dependencies: `mdp_common.xml.h` for fetch/chroma/BPC enums.
- Integration role: common ABI for format lookups and pipe programming.
- Risks: “tile” vs “UBWC” is derived from `fetch_mode` plus compression flag, so incorrect table metadata would misclassify hardware behavior.
- Study notes: `tile_height` is explicit format metadata, relevant to address/layout handling even though these files do not program it directly.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_kms.c`
- Purpose: generic MDP IRQ registration/dispatch helpers shared by MDP variants.
- Important symbols: `update_irq()` recomputes aggregate mask from vblank users plus internal handlers; `mdp_dispatch_irqs()` walks handler list and invokes callbacks outside the spinlock; `mdp_update_vblank_mask()` toggles user-facing vblank bits; `mdp_irq_wait()` implements a temporary waiter using a waitqueue; `mdp_irq_register/unregister()` maintain the handler list.
- Dependencies: `struct mdp_kms`, spinlocks, linked lists, wait queues, variant-specific `set_irqmask()` callback.
- Integration role: small framework under the variant driver (`mdp5_set_irqmask()` et al.) for both vblank and transient housekeeping interrupts.
- Risks: the wait queue is global (`static DECLARE_WAIT_QUEUE_HEAD(wait_event)`), so all instances share it; handler callbacks run unlocked, so they must tolerate concurrent list changes and hardware state changes.
- Study notes: `mdp_kms->in_irq` suppresses immediate mask recomputation during dispatch and defers it to the end of the IRQ walk.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_kms.h`
- Purpose: generic MDP KMS wrapper types, IRQ helper declarations, capability bits, and CSC API.
- Important symbols: `struct mdp_kms_funcs`, `struct mdp_kms`, `struct mdp_irq`; capability defines `MDP_CAP_*`, `MDP_PIPE_CAP_*`, `MDP_LM_CAP_*`; `pipe_supports_yuv()`; `enum csc_type` and `struct csc_cfg`.
- Dependencies: `msm_kms`, list/clock/platform infrastructure, `mdp_format.h`, generated common XML header.
- Integration role: variant-independent contract that `mdp5_kms` extends and that generic helpers operate on.
- Risks: comments still mention `mdp4_irq` in `irq_list`, indicating some historical carryover; no encapsulation around capability bits, so callers must keep semantics aligned.
- Study notes: `mdp_kms_init()` wires the variant function table and initializes IRQ bookkeeping before delegating to `msm_kms_init()`.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/msm_disp_snapshot.c`
- Purpose: asynchronous display-state snapshot trigger and devcoredump publication path.
- Important symbols: `msm_disp_snapshot_state_sync()` allocates `msm_disp_state`, records device pointers, initializes block list, and delegates capture; `_msm_disp_snapshot_work()` serializes capture under `kms->dump_mutex`, optionally logs to console, then publishes a coredump with `dev_coredumpm`; `msm_disp_snapshot_init/destroy()` manage worker and mutex.
- Dependencies: `msm_kms`, kthread worker API, DRM coredump printer, devcoredump framework, snapshot utility functions declared in the companion header.
- Integration role: infrastructure for post-failure diagnostics across display subsystems.
- Risks: `msm_disp_snapshot_init()` logs worker-creation failure but still initializes `dump_work`; callers must ensure they do not queue work on an error pointer later; read callback is `__maybe_unused`, so behavior depends on coredump config.
- Study notes: state capture is intentionally serialized independently of IRQ context and display operation by a dedicated worker plus `dump_mutex`.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/msm_disp_snapshot.h`
- Purpose: snapshot-state type definitions, constants, and API declarations.
- Important symbols: `MSM_DISP_SNAPSHOT_MAX_BLKS`, `REG_DUMP_ALIGN`, `struct msm_disp_state`, `struct msm_disp_state_block`, plus capture/print/free/add-block function prototypes.
- Dependencies: broad DRM and kernel utility headers, `msm_kms.h`, devcoredump, kthread, PM.
- Integration role: shared header for snapshot producer code and per-subsystem snapshot implementations.
- Risks: header is heavyweight and exposes many internal dependencies; block count limit constant exists but is not enforced in the visible code.
- Study notes: `atomic_state` snapshot is part of the coredump object, not just raw register blocks.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/msm_disp_snapshot_util.c`
- Purpose: utility code for capturing/register-dumping/printing/freeing display snapshot state.
- Important symbols: `msm_disp_state_dump_regs()` reads registers in aligned 16-byte rows; `msm_disp_state_print()` prints kernel/module metadata, all blocks, then DRM atomic state; `msm_disp_capture_atomic_state()` acquires all modeset locks and duplicates state; `msm_disp_snapshot_capture_state()` asks DP/DSI/KMS modules to append blocks before capturing atomic state; `msm_disp_snapshot_add_block()` allocates and fills a named dump block.
- Dependencies: generated `UTS_RELEASE`, DRM modeset locking and atomic duplication, DP/DSI snapshot hooks, `kms->funcs->snapshot`, kernel allocators.
- Integration role: common implementation used by `msm_disp_snapshot.c` and any submodule that contributes register regions.
- Risks: register dump size padding and row-count math assume `len` is already aligned; block list growth is unchecked; snapshot captures hardware first and atomic state second, so there is still a small temporal skew.
- Study notes: register offsets are printed relative to each block base, not absolute addresses.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_audio.c`
- Purpose: DisplayPort audio programming for SDP packets, ACR, safe-to-exit tuning, and enable/disable sequencing.
- Important symbols: `struct msm_dp_audio_private`; SDP helpers for stream/timestamp/infoframe/copy-management/ISRC; `msm_dp_audio_setup_acr()` selects hardware mode by link bandwidth code; `msm_dp_audio_prepare()` validates `power_on`, stores channel count, programs SDP/ACR/safe-exit, enables audio, and signals display start; `msm_dp_audio_shutdown()` disables audio only if it had actually been enabled.
- Dependencies: DP bridge/display structures, DP register definitions, SDP pack helper, HDMI codec params, DP display audio handshake helpers.
- Integration role: adapts Linux HDMI-codec style audio requests into DP controller register writes and display clock-lifetime signaling.
- Risks: code relies on DP driver to have clocks powered before codec callbacks; `msm_dp_audio_prepare()` gates on `power_on` rather than connector state, so sequencing elsewhere must keep that flag accurate.
- Study notes: SDP header fields are mostly hard-coded packet types; `HB3` for stream SDP is `channels - 1`, matching IEC channel-count encoding expectations.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_audio.h`
- Purpose: minimal DP-audio public API and session parameters.
- Important symbols: `struct msm_dp_audio` carries `lane_count` and `bw_code`; lifecycle and codec callback declarations.
- Dependencies: platform device, HDMI codec API, DRM bridge forward declaration.
- Integration role: shared API between DP display core and this audio helper.
- Risks: public struct is tiny and mutable, so callers must populate link parameters correctly before `prepare()`.
- Study notes: header comments still describe object construction/ownership in simple module terms rather than DRM audio terms.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_aux.c`
- Purpose: implement DRM DP AUX adapter, including native/I2C transactions, HPD control, sink workarounds for EDID reads, and IRQ completion handling.
- Important symbols: `struct msm_dp_aux_private`; hardware enable/reset/interrupt-clear helpers; `msm_dp_aux_transfer()` validates messages, runtime-resumes device, blocks transfers when detached, applies EDID segment/offset workaround, executes FIFO TX/RX, interprets error status, and resets/calibrates on failures; `msm_dp_aux_isr()` decodes AUX status bits into driver-local error enums and completes waiters; HPD helpers manage HPD enable, interrupt masks, status, and wait-for-assert.
- Dependencies: DRM DP AUX core, PHY calibration, runtime PM, DP register definitions, completion/mutex primitives.
- Integration role: transport layer for DPCD/I2C-over-AUX traffic used by panel detection, link training, EDID reads, and sink status handling.
- Risks: non-compliant EDID helper mutates `offset`/`segment` state across transactions and assumes specific address patterns; transfer path uses `pm_runtime_put_sync()` on every request, which is simple but can be expensive; `aux->native` detection is bitwise and must match DRM request encodings exactly.
- Study notes: address-only transactions are ACKed without touching hardware; external DP transfers are explicitly disabled when no sink is connected, while eDP can still use AUX.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_aux.h`
- Purpose: public AUX/HPD API for the DP subsystem.
- Important symbols: registration, init/deinit/reconfig, HPD enable/mask/status helpers, ISR entry point, and object constructor/destructor.
- Dependencies: DRM DP helper and PHY forward declaration.
- Integration role: header boundary between DP controller/display code and AUX implementation.
- Risks: no explicit lifetime state in the API; callers must order `get/init/register` and `unregister/deinit/put` correctly.
- Study notes: `msm_dp_aux_enable_xfers()` is the policy switch that prevents detached external-DP AUX access.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_ctrl.c`
- Purpose: main DisplayPort controller implementation covering clocks/PHY, link training, stream start/stop, transfer-unit calculation, MSA setup, PSR, PHY test patterns, sink-request handling, and IRQ dispatch.
- Important symbols: `struct msm_dp_ctrl_private`; IRQ mask/ack helpers; mainlink enable/disable/reset; source-parameter and lane-mapping config; very large TU algorithm (`_dp_ctrl_calc_tu()` and helpers) that derives `REG_DP_TU`/valid-boundary programming; link-training stages `msm_dp_ctrl_link_train_1/2()` with fallback rate/lane downshifts; `msm_dp_ctrl_on_link()` and `msm_dp_ctrl_on_stream()` for bring-up; PSR enter/exit/config paths; sink-request handler for compliance patterns and link maintenance; clock init and bulk enable/disable.
- Dependencies: DRM DP helper APIs, PHY and OPP frameworks, clk bulk APIs, panel/link/AUX modules, register definitions, rational/fixed-point helpers, completion-based IRQ waits.
- Integration role: operational core of MSM DP output, orchestrating all controller-facing state transitions between a trained link, an active video stream, PSR, maintenance retraining, and compliance modes.
- Risks: TU math is hardware-specific and difficult to verify; many helper return values from `drm_dp_dpcd_write*()` are only partially checked; some recovery paths recalibrate/reset aggressively and depend on good HPD/link-state reporting; stream/link/core clock state booleans must remain consistent across many exits.
- Study notes: link training is performed first for LTTPRs in reverse order, then for the sink; `on_link()` purposely leaves training pattern active for compliance and clears it later in `on_stream()`; pixel clock is halved for wide-bus or YUV420 modes.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_ctrl.h`
- Purpose: public DP controller API and minimal state shared with higher-level display code.
- Important symbols: `struct msm_dp_ctrl { bool wide_bus_en; }`, lifecycle/on-off calls, IRQ helpers, PSR API, core clock gating API, constructor.
- Dependencies: DP AUX/panel/link headers and PHY forward declaration.
- Integration role: narrow contract used by DP display orchestration code to drive the controller without exposing private internals.
- Risks: public struct only contains `wide_bus_en`, so everything else is opaque and must be kept coherent through calls alone.
- Study notes: there is a declared `msm_dp_ctrl_irq_phy_exit()` prototype with no visible implementation in this subset.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_debug.c`
- Purpose: debugfs reporting and simple compliance-test toggles for DP.
- Important symbols: `msm_dp_debug_show()` dumps link/panel/mode state; `msm_dp_test_data_show()` and `msm_dp_test_type_show()` expose test pattern info when connected; `msm_dp_test_active_write()` toggles `panel->video_test` only when user writes decimal `1`; `msm_dp_debug_init()` registers debugfs files, skipping compliance controls for eDP.
- Dependencies: `CONFIG_DEBUG_FS`, DRM connector/file APIs, DP link/panel state, debugfs/seq_file helpers.
- Integration role: operator-facing inspection hook for current negotiated mode/link state and compliance video-test activation.
- Risks: `msm_dp_debug_init()` accepts a `connector` parameter but does not assign it into `debug->connector` in visible code, which would make reads dereference an uninitialized pointer; the created `dp_test_active` file is mode `0444` despite having a write handler.
- Study notes: this file is the clearest place to inspect runtime link parameters like `v_level`, `p_level`, effective link rate, and compliance request flags.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_debug.h`
- Purpose: conditional declaration of DP debugfs initialization.
- Important symbols: real `msm_dp_debug_init()` prototype under `CONFIG_DEBUG_FS`, stub returning `-EINVAL` otherwise.
- Dependencies: DP panel/link headers, DRM connector/debugfs types via included headers.
- Integration role: lets higher layers call one symbol regardless of kernel debugfs configuration.
- Risks: non-debug builds silently get `-EINVAL`, so callers should not treat debug init failure as fatal.
- Study notes: the header comment says “DisplayPlot debug module,” likely stale wording rather than a different subsystem.
