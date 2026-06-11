## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_audio.c`
- Purpose: platform-specific HDMI/DP audio support for i915 display. It computes audio mode data, programs MMIO audio registers during modesets, exposes state to the HDA component/LPE bridge, and enforces CDCLK/power constraints needed for audio playback.
- Important symbols/configuration: `intel_audio_funcs` selects per-generation hooks (`g4x_audio_funcs`, `ibx_audio_funcs`, `hsw_audio_funcs`); HDMI clock/N tables (`hdmi_audio_clock`, `hdmi_aud_ncts_*bpp`) drive `audio_config_hdmi_pixel_clock()` and `audio_config_hdmi_get_n()`; public entry points are `intel_audio_compute_config()`, `intel_audio_codec_enable()`, `intel_audio_codec_disable()`, `intel_audio_codec_get_config()`, `intel_audio_min_cdclk()`, and component lifecycle helpers.
- Dependencies: heavy use of `intel_de_read/write/rmw()` MMIO helpers, DRM ELD helpers (`drm_eld_size()`, `drm_av_sync_delay()`), atomic/CDCLK code, display WA checks, `i915_audio_component` callbacks, and `intel_lpe_audio_*()` for alternate audio path. Synchronization is via `display->audio.mutex`, connector `eld_mutex`, and atomic modeset locks.
- Integration role: called from display modeset sequencing after link training for enable and before pipe/port shutdown for disable. It mirrors ELD into `display->audio.state[]`, notifies external audio drivers through `pin_eld_notify`, updates HDMI sample-rate-derived N programming, and binds to Linux component framework as `I915_COMPONENT_AUDIO`.
- Risks: a lot of behavior is generation- and transport-specific; wrong transcoder/port matching in `find_audio_state()` or stale `encoder->base.crtc` use can misroute updates; fallback HDMI clock programming can hide unsupported clocks; audio power refcount and GLK forced-CDCLK paths are stateful and easy to imbalance; DSC audio workaround math is sensitive to mode/link parameters and guarded only by runtime warnings.
- Study notes: trace call chains around `display->funcs.audio`, `intel_audio_component_ops`, and `intel_audio_min_cdclk()` together; the important split is legacy G4x ELD buffer programming vs. IBX/HSW “audio component carries ELD” flow.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_audio.h`
- Purpose: public display-side audio interface for the i915 display code.
- Important symbols/configuration: declares hook setup (`intel_audio_hooks_init()`), config computation, codec enable/disable/get-config, CDCLK pre/post handlers, minimum CDCLK query, and init/register/deinit lifecycle.
- Dependencies: forward-declares `intel_display`, `intel_encoder`, `intel_crtc_state`, `drm_connector_state`; implementation lives in `intel_audio.c`.
- Integration role: used by other display code to remain decoupled from generation-specific audio implementation details.
- Risks: interface is thin and stateful; callers must respect sequencing implied by comments/implementation, especially enable-after-link-training and disable-before-port-off.
- Study notes: this header is the stable surface; all platform branching is deliberately hidden behind it.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_audio_regs.h`
- Purpose: MMIO register and bitfield definitions for display audio blocks across G4x, IBX/CPT/VLV, HSW+, DP 2.0, CDCLK timestamping, and audio workarounds.
- Important symbols/configuration: ELD/control regs (`G4X_AUD_CNTL_ST`, `IBX_AUD_CNTL_ST2`, `HSW_AUD_PIN_ELD_CP_VLD`), config/N programming fields (`AUD_CONFIG_*`), M/CTS control, DP 2.0 SDP split (`AUD_DP_2DOT0_CTRL`), pin buffer/CDCLK timestamp regs, `AUD_CONFIG_BE` DSC-related bits, and workaround bits like `DACBE_DISABLE_MIN_HBLANK_FIX`.
- Dependencies: relies on register helper macros from `intel_display_reg_defs.h` such as `_MMIO`, `_MMIO_PIPE`, `_MMIO_TRANS`, `REG_FIELD_PREP`, `REG_BIT`.
- Integration role: ABI-like contract between `intel_audio.c` and hardware; platform-specific audio code uses these symbolic definitions instead of raw constants.
- Risks: many fields are overloaded by generation/pipe/transcoder; mistakes in choosing pipe vs. transcoder addressing are easy and would silently program the wrong hardware block.
- Study notes: worth grouping mentally into three classes: ELD transport, HDMI N/CTS config, and newer WA/timestamp/CDCLK controls.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_backlight.c`
- Purpose: unified backlight control layer for many Intel display generations and panel interfaces. It handles scaling between user brightness, logical panel brightness, and raw PWM duty, plus enable/disable/setup for native PWM, external PWM, DSI DCS, and eDP AUX cases.
- Important symbols/configuration: generic scaling helpers (`scale()`, `clamp_user_to_hw()`, `scale_hw_to_user()`), inversion helpers (`intel_backlight_invert_pwm_level()`, `intel_backlight_level_to_pwm()/from_pwm()`), panel state mutators (`intel_backlight_enable()/disable()/update()/setup()`), optional backlight class device registration, and the per-platform `intel_panel_bl_funcs` tables chosen by `intel_backlight_init_funcs()`.
- Dependencies: panel state in `intel_connector->panel.backlight`, MMIO via `intel_de_*`, VBT-derived config from `panel.vbt.backlight.*`, PWM subsystem APIs, ACPI video policy, DSI/AUX backlight backends, and DRM connector/CRTC state and RPM locking.
- Integration role: this is the main bridge from detected panel capabilities to actual brightness control. `intel_backlight_init_funcs()` selects a backend, `setup()` reads initial hardware/VBT state, runtime helpers expose ACPI/class-device control, and atomic enable/update paths synchronize brightness with modesets.
- Risks: brightness scaling and inversion are subtle because there are three domains (`user`, `hw level`, `PWM duty`); some setups depend on current pipe/CRTC being valid; VBT values can be bogus and are partially clamped; there are many platform-specific enable sequences with ordering dependencies on PWM enable bits and utility pins.
- Study notes: separate “backend PWM engine selection” from “frontend brightness scaling.” The key abstraction is `panel->backlight.funcs` vs. `panel->backlight.pwm_funcs`: the former is the exposed backlight implementation, often wrapping raw PWM functions with inversion/scaling.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_backlight.h`
- Purpose: exported backlight API for the display subsystem.
- Important symbols/configuration: declares initialization/setup/teardown, enable/update/disable, ACPI brightness setter, raw PWM setter, inversion and conversion helpers, plus optional backlight class device registration guarded by `CONFIG_BACKLIGHT_CLASS_DEVICE`.
- Dependencies: forward declarations only; implementation is in `intel_backlight.c`.
- Integration role: gives other display code a small, backend-agnostic interface for panel brightness handling.
- Risks: several functions assume `intel_backlight_init_funcs()` and `intel_backlight_setup()` already established panel backlight state.
- Study notes: the conditional inline stubs keep callers simple when the backlight class device is disabled.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_backlight_regs.h`
- Purpose: MMIO definitions for backlight/PWM registers across legacy, PCH-split, VLV, and BXT/CNP-style hardware, plus utility pin control.
- Important symbols/configuration: legacy PWM control (`BLC_PWM_CTL`, `BLC_PWM_CTL2`, `BACKLIGHT_DUTY_CYCLE_MASK`), PCH CPU/PCH PWM regs, VLV per-pipe regs, BXT controller-specific `BXT_BLC_PWM_{CTL,FREQ,DUTY}`, and `UTIL_PIN_CTL` bits for controller 1 routing/polarity.
- Dependencies: register-definition helpers from `intel_display_reg_defs.h`.
- Integration role: consumed by `intel_backlight.c` to implement platform-specific setup, enable, disable, duty reads/writes, and polarity handling.
- Risks: naming is historically inconsistent (`CTL1` vs `CTL2`, CPU vs PCH), and semantics differ substantially across generations despite similar layouts.
- Study notes: useful to read alongside the per-platform setup/enable functions; each backend in `intel_backlight.c` maps almost one-to-one onto a subset of these macros.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_bios.c`
- Purpose: parses the Video BIOS Table (VBT/BDB) and translates firmware-provided display metadata into normalized `display->vbt` and `panel->vbt` state: ports, panel type, timings, backlight, eDP/PSR/DRRS/DSI/DSC capabilities, and debug exposure.
- Important symbols/configuration: low-level BDB walkers (`_get_blocksize()`, `find_raw_section()`, `init_bdb_blocks()`), panel-type resolution (`get_panel_type()` with OpRegion/VBT/PNPID/fallback), panel parsers (`parse_lfp_*`, `parse_generic_dtd()`, `parse_edp()`, `parse_psr()`, `parse_mipi_*()`), device/port parsers (`parse_general_definitions()`, `parse_ddi_ports()`), lookup helpers (`intel_bios_encoder_*` family), and VBT acquisition/validation (`intel_bios_is_valid_vbt()`, `firmware_get_vbt()`, `oprom_get_vbt()`, `intel_bios_get_vbt()`).
- Dependencies: DRM EDID/DSC/DP helpers, OpRegion and ROM accessors, runtime display info, GMBUS pin validation, `intel_vbt_defs.h` private structs, kernel firmware/debugfs/list utilities, and panel/CRTC state structures.
- Integration role: `intel_bios_init()` runs early to populate global display VBT state and child device list; `intel_bios_init_panel_early/late()` fill per-panel state, including fixed modes and backlight/PSR/eDP data; many later subsystems query this file through helpers like `intel_bios_encoder_data_lookup()`, `intel_bios_hdmi_ddc_pin()`, and `intel_bios_get_dsc_params()`.
- Risks: parser robustness matters because inputs are firmware-controlled and often malformed. This code carries many defensive checks, fixups, and fallbacks, but still contains implicit version assumptions, generated synthetic blocks (`generate_lfp_data_ptrs()`), and platform-specific port/pin remaps that are easy to regress. Sequence parsing for MIPI is particularly brittle because format versions differ and bad lengths can cascade.
- Study notes: best mental model is three layers: acquire/validate raw VBT, copy selected BDB blocks into trusted internal storage, then derive normalized feature state. The `intel_bios_encoder_*` helpers are the externally relevant API; most of the file exists to make those answers reliable despite broken firmware.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_bios.h`
- Purpose: public interface for VBT-derived display/panel capability queries and lifecycle.
- Important symbols/configuration: `enum intel_backlight_type`; init/fini functions for global VBT and per-panel state; presence/capability queries (`intel_bios_is_*`, `intel_bios_encoder_supports_*`); signal/config helpers for link rate, lane count, AUX/DDC mapping, TMDS clock, level shift, lane reversal, HPD invert, and DSC parameter extraction.
- Dependencies: forward declarations for display/panel/encoder/EDID state; implementation is in `intel_bios.c`.
- Integration role: isolates the rest of i915 display code from raw VBT structures; callers consume parsed policy instead of touching firmware data directly.
- Risks: many helpers are version-gated in the implementation and may return neutral defaults (`0`, `false`, `PORT_NONE`) when data is absent; callers must distinguish “unsupported” from “not described.”
- Study notes: this header is the clean contract; the comment explicitly says private VBT structs should stay hidden in `intel_vbt_defs.h`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_bo.c`
- Purpose: thin wrapper layer that forwards display-side GEM/BO questions to the parent driver interface.
- Important symbols/configuration: simple delegators such as `intel_bo_is_tiled()`, `intel_bo_is_userptr()`, `intel_bo_is_shmem()`, `intel_bo_is_protected()`, `intel_bo_key_check()`, `intel_bo_fb_mmap()`, `intel_bo_read_from_page()`, `intel_bo_describe()`, `intel_bo_framebuffer_init()/fini()/lookup()`.
- Dependencies: `display->parent->bo` function table from `drm/intel/display_parent_interface.h`, GEM/DRM framebuffer types, and `to_intel_display(obj->dev)`.
- Integration role: decouples the display code from the concrete memory-object implementation, letting the display side ask generic questions or perform framebuffer-related BO operations through the parent interface.
- Risks: null-checking is inconsistent by design: some hooks are optional and guarded (`is_tiled`, `describe`), while others are assumed mandatory (`is_protected`, `key_check`, framebuffer ops). If parent interface contracts are violated, these wrappers will dereference null function pointers.
- Study notes: this file has no policy; it exists to keep BO ownership outside the display subtree while preserving a display-local call surface.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_bo.h`
- Purpose: header for the display-side BO wrapper API.
- Important symbols/configuration: declares query helpers for tiling/userptr/shmem/protection, mmap/page-read utilities, BO description, and framebuffer BO init/fini/lookup helpers.
- Dependencies: forward declarations for GEM, DRM file/framebuffer structs, `seq_file`, `vm_area_struct`, and `intel_display`.
- Integration role: small abstraction boundary so display code can use BO services without importing parent implementation details directly.
- Risks: the header exposes a broad enough API that callers may assume uniform behavior, but optional-vs-required backend hooks are only visible in the `.c` implementation.
- Study notes: paired closely with `intel_bo.c`; no standalone logic here.
