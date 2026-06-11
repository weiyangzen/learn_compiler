## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite.c`
- Purpose: implements i915 overlay/sprite plane support across several hardware generations (`g4x/ilk/snb`, `ivb/hsw/bdw`, `vlv/chv`), including plane validation, register programming, format selection, color handling, and plane object creation.
- Important symbols: per-platform control-word builders (`vlv_sprite_ctl()`, `ivb_sprite_ctl()`, `g4x_sprite_ctl()`), min-CDCLK calculators (`vlv_plane_min_cdclk()`, `ivb_plane_min_cdclk()`, `hsw_plane_min_cdclk()`, `g4x_sprite_min_cdclk()`), update paths split into `update_noarm` vs `update_arm`, and the factory `intel_sprite_plane_create()`.
- Color/config logic: CHV pipe B gets explicit CSC programming via `chv_sprite_update_csc()`. VLV/CHV also use CLRC and gamma helpers for YUV range expansion and linear gamma. IVB/HSW have sprite gamma handling, including the FP16 amplitude workaround in `ivb_sprite_linear_gamma()`.
- Dependencies: DRM atomic/plane helpers, DRM fourcc/color APIs, framebuffer helpers like `intel_fb_xy_to_linear()`, power/uncore MMIO access via `intel_de_{read,write}_fw()`, and register encodings from `intel_sprite_regs.h`.
- Integration role: binds hardware-specific callbacks into `struct intel_plane`, exposes supported formats/modifiers/rotations/color properties to DRM, and enforces plane-specific constraints before atomic commit.
- Risks: many platform-specific branches with subtly different register semantics; several comments note single-buffered registers, so updates may not be fully atomic; scaling and stride limits are hardware-specific and easy to regress; CHV cannot combine rotate-180 with reflect-X; unsupported formats fall into `MISSING_CASE()` and return `0`, which is a hard failure path.
- Study notes: the creation path is the best entry point. Follow `intel_sprite_plane_create()` to see which ops each platform gets, then map `*_ctl()` bit assembly to `intel_sprite_regs.h`, and finally inspect `*_check()` to understand what userspace requests are rejected before programming.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite.h`
- Purpose: public header for sprite-plane creation and a few shared validation/timing helpers.
- Important symbols: `intel_sprite_plane_create()`, `intel_plane_check_src_coordinates()`, `chv_plane_check_rotation()`, and per-platform CDCLK helpers for IVB/HSW/VLV.
- Dependencies: forward declarations only; full type details live elsewhere in i915 display code.
- Integration role: gives other display modules access to sprite-plane construction and a few checks without exposing implementation details from `intel_sprite.c`.
- Risks: the `#ifdef I915` split changes behavior significantly; non-I915 builds get a stubbed `intel_sprite_plane_create()` returning `NULL`, so callers must tolerate that build-time configuration.
- Study notes: this file is mainly an API boundary; pair it with `intel_sprite.c` to see which helpers are intended to be reused outside the implementation unit.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite_regs.h`
- Purpose: register map and bitfield definitions for sprite/overlay hardware across legacy DVS, IVB/HSW sprite, and VLV/CHV sprite blocks.
- Important symbols: control registers (`DVSCNTR`, `SPRCTL`, `SPCNTR`), stride/position/size/surface/offset registers, scaling registers, gamma tables, VLV color-range controls, and CHV pipe-B CSC registers.
- Configuration details: macros encode generation-specific format fields, tiling bits, rotation bits, color-key bits, gamma enable/disable bits, and YUV encoding/range selection. CHV CSC fields define signed fixed-point coefficient/offset/clamp packing.
- Dependencies: `intel_display_reg_defs.h` for `_MMIO`, `_PIPE`, `REG_FIELD_PREP`, `REG_BIT`, `REG_GENMASK`, and plane/pipe enums used in the VLV/CHV addressing macros.
- Integration role: this header is the ABI between sprite programming code and actual display-engine register layouts; `intel_sprite.c` builds control words and writes these MMIO locations.
- Risks: many fields are generation-specific but similarly named; using the wrong macro family would silently misprogram hardware. The VLV/CHV macros rely on plane-index arithmetic (`PLANE_SPRITE0`) and are especially easy to misuse.
- Study notes: read this alongside the three `*_sprite_ctl()` implementations and the `*_update_arm()` functions to see exactly how software-level plane state becomes register values.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite_uapi.c`
- Purpose: implements the userspace-facing colorkey ioctl path for sprite planes.
- Important symbols: `intel_sprite_set_colorkey_ioctl()`, `intel_plane_set_ckey()`, and `has_dst_key_in_primary_plane()`.
- Behavior: validates `drm_intel_sprite_colorkey.flags`, rejects simultaneous source+destination keying, forbids destination keying on VLV/CHV, looks up the overlay plane by `plane_id`, and commits the change through an internal atomic state.
- Platform-specific policy: source keying is cleared if applied to the primary plane; on display version 9+ destination keying is effectively configured on the primary plane, so sprite-plane requests may be redirected or suppressed.
- Dependencies: DRM atomic state allocation/lookup/commit, modeset acquire context/backoff for `-EDEADLK`, plane lookup via `drm_plane_find()`, and i915 plane/crtc wrappers.
- Integration role: bridges legacy i915 colorkey userspace API onto modern atomic plane state.
- Risks: behavior depends heavily on plane type and display generation; destination-key rules on SKL+ are easy to misunderstand; plane lookup explicitly requires `DRM_PLANE_TYPE_OVERLAY`, so the ioctl will not operate on arbitrary planes even if ids are valid.
- Study notes: the key design point is that this is not direct register programming; it mutates plane state and lets normal atomic commit machinery apply the change.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite_uapi.h`
- Purpose: tiny header exporting the sprite colorkey ioctl implementation.
- Important symbols: `intel_sprite_set_colorkey_ioctl()`.
- Dependencies: only forward declarations for `drm_device` and `drm_file`.
- Integration role: lets ioctl dispatch code call into the sprite-UAPI implementation without pulling in private internals.
- Risks: none in the header itself beyond the fact that it exposes a legacy UAPI entrypoint whose semantics are platform-conditional in the `.c` file.
- Study notes: pair with `intel_sprite_uapi.c`; there is no other API surface here.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tc.c`
- Purpose: manages USB Type-C display PHY ownership/mode transitions for TC ports, including legacy, DP-alt, and TBT-alt handling across multiple Intel platform families.
- Important symbols: `struct intel_tc_port`, `struct intel_tc_phy_ops`, mode enum `tc_port_mode`, platform-specific ops tables (`icl_tc_phy_ops`, `tgl_tc_phy_ops`, `adlp_tc_phy_ops`, `xelpdp_tc_phy_ops`), and public lifecycle/locking helpers like `intel_tc_port_init_mode()`, `intel_tc_port_lock()`, `intel_tc_port_get_link()`, `intel_tc_port_put_link()`, and `intel_tc_port_link_reset()`.
- Core logic: abstracts platform differences behind `phy_ops`; determines live mode from HPD/FIA/TCSS state, acquires/relinquishes PHY ownership, blocks/unblocks TC-cold power, tracks pin assignment and max lane count, and keeps a reference-counted “link held” model so idle PHYs can be disconnected later by delayed work.
- Dependencies: display power domains, HPD/interrupt registers, DDI buffer control, DP/MST helpers, modeset locking, workqueues, and many platform register headers (`cx0`, `dkl`, `mg`, TCSS/FIA-related regs).
- Integration role: central coordination layer for all Type-C display outputs. Other display code asks it whether a TC port is connected/usable, what lane count it supports, and when PHY ownership must be acquired or reset.
- Risks: concurrency is nontrivial: `tc->lock`, power-domain wakerefs, delayed disconnect work, and delayed link-reset work all interact. Platform behavior differs materially for readiness/ownership and “default mode” semantics. Error handling often falls back to default mode or delayed recovery, which can hide root cause if not traced carefully.
- Study notes: start with `intel_tc_port_init()` to see platform dispatch, then read the generic flow (`tc_phy_get_current_mode()`, `tc_phy_connect()`, `intel_tc_port_update_mode()`), and only after that dive into one platform’s `phy_ops`. The public lock/get_link/put_link API explains how the rest of the driver is expected to hold the PHY stable.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tc.h`
- Purpose: public interface and shared enum definitions for Type-C display-port management.
- Important symbols: `enum intel_tc_pin_assignment` with detailed pin/cable signaling documentation, plus public helpers for mode queries, lane-count queries, link ownership, reset work, suspend/init/cleanup, and debug info.
- Dependencies: only forward declarations here; implementation is in `intel_tc.c`.
- Integration role: defines the contract used by DDI/DP code and other display components to interact with TC ports without knowing platform internals.
- Risks: the enum values are explicitly register ABI and must remain fixed; changing them would break decoding of `PORT_TX_DFLEXPA1` / `TCSS_DDI_STATUS`.
- Study notes: the extensive comments on pin assignments are important because later code maps those raw values directly into maximum lane count and link capability decisions.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tdf.h`
- Purpose: declares the display-side transient-data-flush hook for Xe2+ caching coherency requirements.
- Important symbols: `intel_td_flush(struct intel_display *display)`.
- Configuration detail: under `I915`, the function is an inline no-op; otherwise it is externally defined.
- Integration role: gives display flip/update code a place to request cache flushes when display surfaces may have been rendered with transient L3:XD caching modes.
- Risks: the conditional no-op means call sites must rely on build/platform selection rather than runtime behavior; misunderstanding the `#ifdef I915` split could cause someone to assume flushing always happens.
- Study notes: this header is purely declarative, but its comment captures the intended coherency contract: display engine is not coherent with CPU/GPU caches, so software must flush before scanout-visible flips.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tv.c`
- Purpose: legacy integrated TV-out support for older Intel chipsets, covering connector detection, TV mode synthesis, scaling/margins, and hardware programming for composite, S-video, and component outputs.
- Important symbols: large static data tables (`filter_table`, `tv_modes`, color conversion and level tables), `struct tv_mode`, `struct intel_tv_connector_state`, mode conversion/scaling helpers, detection helpers (`intel_tv_detect_type()`), config path (`intel_tv_compute_config()` / `intel_tv_get_config()`), and enable path (`intel_tv_pre_enable()`, `intel_enable_tv()`, `intel_disable_tv()`).
- Configuration logic: TV formats are table-driven, including oversampling, interlace/progressive flags, subcarrier DDA parameters, burst timing, margins, and color-conversion constants. Modes exposed to userspace are synthesized by scaling TV timings to common input resolutions.
- Dependencies: DRM connector/encoder helpers, EDID/probe infrastructure, i915 load-detect path, DPLL clock computation, display IRQ helpers, TV-specific MMIO register definitions, and BIOS presence detection.
- Integration role: encapsulates an entire legacy output pipeline, from probing physical connector type via DAC sense to programming timing/filter/CSC/window registers before enabling the TV encoder.
- Risks: many hard-coded “magic number” tables and analog-TV-specific timing assumptions; detection temporarily reprograms hardware and disables TV interrupts; gen3 has special width/scaling constraints; several paths depend on maintaining plausible vblank behavior even though TV encoder timing stalls the pipe in nonstandard ways.
- Study notes: the main conceptual split is between static standards data (`tv_modes` and CSC/levels tables) and runtime adaptation (`intel_tv_compute_config()` plus margin/scaling helpers). The long comment in `intel_tv_compute_config()` is important because it explains why pipe timings and scanline behavior are only approximate under TV output.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tv.h`
- Purpose: public init hook for integrated TV support.
- Important symbols: `intel_tv_init(struct intel_display *display)`.
- Configuration detail: under `I915` it is declared normally; otherwise a stub inline does nothing.
- Integration role: allows higher-level display initialization code to probe/create the TV encoder/connector when supported.
- Risks: functionality is entirely compile-time gated; non-I915 consumers silently get no TV support.
- Study notes: minimal header; the substantive behavior is all in `intel_tv.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tv_regs.h`
- Purpose: register definitions and field encodings for the legacy TV encoder block.
- Important symbols: `TV_CTL`, `TV_DAC`, CSC registers, color knob/level registers, horizontal/vertical timing control registers, subcarrier DDA control, window position/size, filter controls, closed-caption registers, and filter coefficient table MMIO ranges.
- Configuration details: documents oversampling selections, analog output routing, PAL burst/trilevel sync flags, load-detect/test modes, CSC coefficient encodings, scaling fields, and DAC sense/status semantics.
- Dependencies: `intel_display_reg_defs.h` MMIO helpers and bit macros.
- Integration role: hardware ABI used by `intel_tv.c` for detection and programming. The source file writes these registers almost one-for-one from `tv_mode` and connector state.
- Risks: several comments note preserved bits and hardware quirks; some registers represent packed analog-domain encodings that are not obvious from field widths alone. Misusing test-mode or DAC override fields would affect detection and output voltage behavior.
- Study notes: this file is easiest to understand after reading `set_tv_mode_timings()`, `set_color_conversion()`, and `intel_tv_detect_type()` in `intel_tv.c`, which show the intended write patterns.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vblank.c`
- Purpose: implements vblank/frame-count/scanline/timestamp logic for Intel display pipes, including platform quirks, VRR-aware timing updates, and “vblank evasion” for safe register programming around latch points.
- Important symbols: `i915_get_vblank_counter()`, `g4x_get_vblank_counter()`, `intel_crtc_get_vblank_timestamp()`, `intel_get_crtc_scanline()`, `intel_crtc_update_active_timings()`, `intel_vblank_evade_init()`, `intel_vblank_evade()`, and helpers like `intel_mode_vblank_start()` / `intel_mode_vtotal()`.
- Core logic: derives frame/vblank count either from frame+pixel counters or dedicated frame counters; computes scanline from either `PIPEDSL` or timestamp registers on problematic outputs; adjusts scanline interpretation with `intel_crtc_scanline_offset()`; updates active timing constants during VRR/LRR changes under careful locking; and waits outside a critical scanline window before double-buffered register writes.
- Dependencies: DRM vblank/timestamp helpers, MMIO register access, VRR helpers, color/DSB checks, jiffies/time conversion helpers, and i915 uncore locking on builds that need cacheline-serialized register reads.
- Integration role: provides the low-level timing truth used by vblank interrupt handling, timestamping, atomic commit synchronization, and some output-specific workarounds such as TV and VLV/CHV DSI behavior.
- Risks: hardware timing semantics vary by generation and output type; comments explicitly call out HSW DSL read quirks, TV-output frame-counter breakage, DSI early scanline behavior, and HDMIs having different scanline offsets on HSW+. Incorrect locking would yield inconsistent timestamps during seamless timing changes.
- Study notes: the big block comment at the top is foundational. Then read `__intel_get_crtc_scanline()`, `i915_get_crtc_scanoutpos()`, and `intel_vblank_evade_*()` together, since they define how the driver reasons about “where the beam is” and when atomic updates are safe.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vblank.h`
- Purpose: header exporting vblank/scanline/timing helpers and the vblank-evasion context structure.
- Important symbols: `struct intel_vblank_evade_ctx`, mode-geometry helpers, timestamp/scanline APIs, active-timing update API, `intel_pre_commit_crtc_state()`, and `intel_crtc_vblank_length()`.
- Dependencies: forward declarations only plus basic kernel time/types.
- Integration role: shared interface for atomic commit code and display pipe code that must reason about vblank windows, active timings, or scanline position.
- Risks: callers of `intel_vblank_evade()` must already have vblank interrupts enabled; that contract is only documented here and enforced implicitly by usage.
- Study notes: this header is a concise map of the services implemented in `intel_vblank.c`; `intel_vblank_evade_ctx` is the most important cross-file data structure.
