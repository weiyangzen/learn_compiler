## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpll_mgr.h`
Declares the display PLL manager interface and the shared state model used by atomic modesets. Key items are `enum intel_dpll_id` with platform-specific aliasing onto reused numeric IDs, per-platform HW state unions (`i9xx`/`hsw`/`skl`/`bxt`/`icl`/`mpllb`/`cx0pll`/`ltpll`), `struct intel_dpll_state`, `struct dpll_info`, and `struct intel_dpll`; integration points include compute/reserve/release/enable/disable/sanitize/verify helpers and PLL-to-port mapping helpers. Main risk is that many IDs intentionally overlap across generations, so callers must stay platform-scoped; study this with the atomic state lifecycle and how `pipe_mask`, `active_mask`, and `wakeref` reflect logical ownership vs actual enablement.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpt.c`
Implements DPT configuration and suspend/resume handling for display page-table backed framebuffers. `intel_dpt_configure()` toggles DPT disable bits differently on display ver 13 vs 14, while `intel_dpt_suspend()`/`resume()` iterate all framebuffers under `fb_lock` and forward to `intel_parent_dpt_*()` for `fb->dpt` objects. Integration is with framebuffer lifetime and system PM ordering; risk is strict sequencing dependence on GGTT suspend/resume and generation-specific register selection.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpt.h`
Small header exporting the DPT control surface for CRTC setup and system PM. It depends only on forward declarations of `intel_crtc` and `intel_display`; study it alongside framebuffer code that decides when DPT is used, since this header itself carries no policy.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dram.c`
Detects DRAM topology/type/frequency across many Intel generations using uncore, IOSF sideband, PCODE, and MCHBAR registers. Important paths are legacy `intel_mem_freq()`/`intel_fsb_freq()`, Skylake/ICL channel DIMM parsing, Broxton DIMM decoding, and modern `xelpdp_get_dram_info()`; `intel_dram_detect()` allocates `display->dram.info` and dispatches by display generation. Risks are heavy dependence on undocumented/encoded register fields, many `MISSING_CASE()` fallbacks, and deliberately non-fatal probe failures; study the generation split carefully because field meanings change between SKL, ICL, Gen12, and Xe_LPD.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dram.h`
Defines `struct dram_info` and the public DRAM query helpers. The enum includes mainstream and discrete-memory types (`GDDR`, `GDDR_ECC`), and the struct mixes frequency, topology, and bandwidth-affecting booleans such as `ecc_impacting_de_bw`; integration role is as cached platform capability data rather than active control.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_drrs.c`
Implements DRRS state switching, idleness tracking, and debugfs controls for internal panels. Core symbols are `intel_drrs_activate()/deactivate()`, `intel_drrs_invalidate()/flush()`, delayed downclock work, `busy_frontbuffer_bits`, and the distinction between pipeconf-based vs M/N-based switching depending on transcoder capability. Integration is with frontbuffer tracking, atomic CRTC state, joiner pipes, and debugfs; risks are concurrency/order sensitivity around `crtc->drrs.mutex`, delayed work cancellation, and manual debugfs toggles waiting on `commit->hw_done`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_drrs.h`
Exports DRRS capability checks, activation hooks, frontbuffer notifications, and debugfs setup. The header shows DRRS is CRTC-centered and connector-informed (`intel_drrs_connector_debugfs_add()`), but all behavior is implemented elsewhere; study it with panel DRRS capability discovery and frontbuffer invalidation sources.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsb.c`
Implements Display State Buffer command construction, submission, chaining, waits, polling, GOSUB, IRQ handling, and buffer management indirection through `display->parent->dsb`. Important pieces are the in-memory instruction encoder (`intel_dsb_emit`, indexed/direct writes, wait opcodes), timing helpers for VRR/vblank/PSR-safe windows, alignment/cacheline rules, `intel_dsb_prepare()/commit()/wait()`, and error interrupt handling. This is a central batching/offload path for display register programming on Gen12+; risks are high because correctness depends on exact hardware alignment, scanline math, workarounds (`Wa_16024917128`), busy-state handling, and the fact that DSB can only write registers, never read.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsb.h`
Declares the public DSB API: prepare/build/finish/commit/wait plus helpers for writes, waits, chaining, and IRQ handling. `enum intel_dsb_id` exposes up to three engines, and the API surface makes DSB usage look like a write-command builder layered on atomic state timing decisions; study it together with the register definitions and CRTC commit flow.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsb_regs.h`
Defines the MMIO layout and bitfields for DSB engines (`HEAD`, `TAIL`, `CTRL`, `POLL*`, `STATUS`, `INTERRUPT`, `PMCTRL`, `CHICKEN`, etc.). These macros are ABI-critical to the hardware interface, and several comments capture generation-specific availability plus some suspicious field-name typos (`DSB_MMIO_DEAD_CLOCK_COUNT_MASK` vs `...CLOCKS...`, `DSB_RM_READY_TIMEOUT_VALUE` use); study this file when validating encoder logic or reviewing register programming bugs.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi.c`
Provides small generic DSI helpers: panel power-cycle waiting, shutdown hook, bitrate/TLPX calculations, mode enumeration/validation, host bootstrap, and panel orientation selection. It depends on DRM MIPI DSI helpers and panel helpers; integration role is common support shared by DSI transport-specific code. Risks are modest but include fallback assumptions (`bpp < 0` coerced to 16, host/device objects created without full driver-model registration) and reliance on fixed-mode panel validation.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi.h`
Defines `struct intel_dsi` and `struct intel_dsi_host`, the main per-encoder state for DSI panels. Important configuration fields include lane count, mode type, dual-link mode, pixel format, VBT-derived timings/delays, GPIO handles, and per-port host/device pointers; this is the shared state container used by VBT parsing, backlight, and transport code, so field semantics are worth mapping carefully before tracing enable sequences.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_dcs_backlight.c`
Implements panel backlight control over standard MIPI DCS commands. The main flow is `dcs_setup_backlight()` choosing precision/max level, `dcs_set_backlight()` pushing brightness to all configured BL ports, and enable/disable helpers toggling `CONTROL_DISPLAY_*` plus CABC power-save state; `intel_dsi_dcs_init_backlight_funcs()` installs these ops only for `INTEL_BACKLIGHT_DSI_DCS`. Risks are weak error handling around DCS reads/writes and per-port side effects via temporary `mode_flags` mutation.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_dcs_backlight.h`
Exports the single initializer that binds DCS backlight ops into an `intel_connector`. It is a narrow integration header; study it with panel VBT backlight type selection.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_vbt.c`
Parses and executes VBT MIPI sequence elements for DSI panels, plus VBT-derived DSI parameter initialization and optional GPIO setup hacks for BYT/CHV. Important machinery includes sequence element executors (`SEND_PKT`, `DELAY`, `GPIO`, `I2C`, `SPI`, `PMIC`), `intel_dsi_vbt_exec_sequence()`, `intel_dsi_vbt_init()`, and `intel_dsi_vbt_gpio_init()`; it bridges static BIOS/VBT data into runtime panel bring-up behavior. Risks are significant: sequence parsing depends on versioned binary layouts, some operations are unsupported or skipped, GPIO handling contains platform-specific hacks, and several paths assume side effects from partially registered MIPI devices.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_vbt.h`
Public header for VBT-driven DSI setup and sequence execution. The interface is intentionally small: initialize fields, initialize helper GPIOs, execute named sequence blocks, and log parameters; the interesting behavior is all in the parser/executor implementation.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_vbt_defs.h`
Defines the VBT binary schema used by DSI code: sequence IDs, sequence element IDs, `struct mipi_config`, and `struct mipi_pps_data`. This file is effectively a firmware/BIOS ABI contract with packed bitfields and version-dependent semantics, so correctness depends on matching the VBT layout exactly; note the explicit comment that spec naming for assert/deassert reset is inverted.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dvo.c`
Implements legacy DVO output discovery and encoder/connector plumbing around external DVO chips. Key pieces are the static device table (`sil164`, `ch7xxx`, `ivch`, `tfp410`, `ch7017`, `ns2501`), per-chip `intel_dvo_dev_ops`, DVO register programming in pre-enable/enable/disable, and connector mode/detect flows using GMBUS/bit-banging and optional panel fixed modes. Integration role is old display-output support; risks include fragile device probing, temporary DPLL 2x clock forcing for `ns2501`, and dependence on external chip ops for actual correctness.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dvo.h`
Thin wrapper exposing `intel_dvo_init()` only when `I915` is enabled. It shows DVO support is optional and self-contained; no policy lives here.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dvo_dev.h`
Defines the driver-side abstraction for external DVO chips: `struct intel_dvo_device` plus `struct intel_dvo_dev_ops`. The ops cover init, DPMS, mode validation/programming, detect, hardware-state query, destroy, and debug dump; this is the contract the generic DVO encoder uses, so studying individual chip backends would be the next step.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dvo_regs.h`
Hardware register definitions for DVO port control and source-dimension programming. `DVO(port)` packs enable, pipe select, sync polarity, data order, and stall controls; `DVO_SRCDIM(port)` programs input dimensions. This is low-level ABI material for the legacy DVO path and should be read with `intel_dvo_pre_enable()`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_encoder.c`
Contains generic encoder utilities shared across output types: delayed link-check work setup/queue/flush, global HPD block/unblock helpers, suspend/shutdown iteration over all encoders, and `intel_dig_port_alloc()`. Integration is broad because many encoder classes reuse these helpers; main risk is lifecycle ordering around modeset locks and post-lock `suspend_complete`/`shutdown_complete` callbacks.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_encoder.h`
Public declarations for the generic encoder helper layer plus digital-port allocation. The exported surface makes explicit that link checking is workqueue-driven and HPD suppression is global per-display.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb.c`
This is the core framebuffer-layout and modifier policy implementation for i915 display. It defines modifier descriptors, modifier-specific format overrides, CCS/aux/clear-color plane mapping, tiling geometry, stride/alignment rules, framebuffer view generation (`normal`, `rotated`, `remapped`), DPT eligibility, remap/rotation sizing, offset math, and final framebuffer object initialization/destruction/dirty handling. Integration spans DRM framebuffer creation, plane validation, DPT creation, frontbuffer flushing, and hardware scanout constraints; risks are high because many rules are generation- and modifier-specific, some views are mutually exclusive (`rotation` vs POT remap), and subtle offset/stride/alignment mistakes would corrupt scanout.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb.h`
Declares the public framebuffer helper API: modifier capability queries, CCS plane mapping, tile geometry, offset helpers, GTT view computation, framebuffer creation, and DPT checks. This header is effectively the contract between framebuffer policy and plane programming/pinning code, so it is a good map for the major abstractions introduced in `intel_fb.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb_pin.c`
Handles pinning framebuffer GEM objects either directly into GGTT or through DPT-backed page tables, and wires the result into plane state. `intel_fb_pin_to_ggtt()` manages RPM, WW locking, migration/pinning/fencing, while `intel_fb_pin_to_dpt()` binds the object into the DPT VM and `intel_plane_pin_fb()` chooses the path based on `intel_fb_uses_dpt()`, then computes `plane_state->surf`; unpin reverses both routes. Integration is with plane commit preparation and memory-placement constraints; risks are around migration races, WW deadlock handling, fence requirements on older gens, dual-VMA lifetime in DPT mode, and strict alignment/vtd-guard assumptions.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb_pin.h`
Exports framebuffer pin/unpin helpers and `intel_fb_get_map()`. It is the narrow interface between plane setup code and the pinning implementation, with the important split between raw GGTT pinning and higher-level plane pin/unpin orchestration.
