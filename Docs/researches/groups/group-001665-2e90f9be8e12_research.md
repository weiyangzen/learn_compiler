## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_plane.c`
- Purpose: core i915 display plane helper implementation for atomic state lifecycle, plane visibility/rate calculations, async flip eligibility, framebuffer prepare/cleanup, panic scanout access, and per-CRTC plane commit ordering.
- Important symbols/configuration: `intel_plane_alloc/free`, `intel_plane_duplicate_state`, `intel_plane_destroy_state`, `intel_plane_atomic_check`, `plane_atomic_check`, `intel_plane_atomic_check_with_state`, `intel_crtc_planes_update_{noarm,arm}`, `intel_plane_check_clipping`, `intel_plane_check_src_coordinates`. The file also owns key plane-state translations between `uapi` and `hw`, plus generation-specific logic via `DISPLAY_VER()`, platform flags, and plane ids.
- Dependencies: heavy on DRM atomic helpers (`__drm_atomic_helper_*`, damage helpers, framebuffer refs/fences), i915 display state objects (`intel_crtc_state`, `intel_plane_state`, `intel_atomic_state`), watermark/scaler helpers (`skl_update_scaler_plane`, `skl_plane_relative_data_rate`), PSR/panic helpers, fb pinning, and fence/reservation handling.
- Integration role: this is the main bridge from generic DRM plane operations into i915 hardware-facing plane programming. The check path builds `enabled/active/scaled/nv12/async_flip` bitmasks and rate arrays in `intel_crtc_state`; the commit path splits non-arming vs arming writes and preserves SKL+ DDB ordering constraints.
- Risks: very branchy generation/platform behavior; joiner-secondary planes reuse primary UAPI state; NV12 UV/Y linking mutates plane participation dynamically; `prepare_fb` relies on fence chaining around modesets; visibility, watermark, and async-flip state interact in subtle ways; panic scanout only supports selected tilings/modifiers.
- Study notes: follow the path `intel_plane_atomic_check()` -> `plane_atomic_check()` -> `intel_plane_atomic_check_with_state()` -> `intel_plane_atomic_calc_changes()`. For runtime programming, compare `intel_crtc_planes_update_noarm()` with `intel_crtc_planes_update_arm()`. NV12 handling is centered in `icl_check_nv12_planes()`/`link_nv12_planes()`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_plane.h`
- Purpose: public declaration surface for plane helpers used elsewhere in i915 display code.
- Important symbols/configuration: exposes allocation/state helpers, rate helpers (`intel_adjusted_rate`, `intel_plane_pixel_rate`, `intel_plane_data_rate`), commit helpers (`intel_plane_update_*`, `intel_crtc_planes_update_*`), validation helpers (`intel_plane_check_clipping`, `intel_plane_check_src_coordinates`), and atomic orchestration (`intel_plane_add_affected`, `intel_plane_atomic_check`).
- Dependencies: forward-declares DRM and i915 plane/CRTC/atomic structs to keep consumers decoupled from implementation details.
- Integration role: this header is the contract that lets per-platform plane code, CRTC code, and atomic code call into the common plane engine in `intel_plane.c`.
- Risks: interface is broad, so callers depend on subtle state preconditions from the implementation; unlocked/hardware-state helpers are easy to misuse without reading the `.c` flow. Minor maintainability signal: the parameter name `dsbx` in `intel_crtc_planes_update_arm()` differs from the implementation’s `dsb`.
- Study notes: pair this header with `intel_plane.c`; most exported functions correspond directly to one implementation block there.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pmdemand.c`
- Purpose: maintains and programs display PM Demand state on newer platforms, as a global atomic object derived from bandwidth, DBUF, CDCLK, pipe clocks, and active PHY usage.
- Important symbols/configuration: `struct pmdemand_params`, `struct intel_pmdemand_state`, `intel_pmdemand_init`, `intel_pmdemand_atomic_check`, `intel_pmdemand_pre_plane_update`, `intel_pmdemand_post_plane_update`, `intel_pmdemand_program_dbuf`, and the internal `intel_pmdemand_update_params()` max-merging logic. Platform gating starts at `DISPLAY_VER(display) >= 14`, with Xe3 (`>= 30`) using different pipe/dbuf field handling.
- Dependencies: hooks into i915 global atomic state machinery, CDCLK/BW/DBUF state providers, connector/encoder state, display MMIO helpers (`intel_de_*`), wait queues/mutexes, and hardware register definitions in `intel_display_regs.h`.
- Integration role: computes PM demand parameters during atomic check, locks/serializes a global object when needed, then issues register programming before and after plane updates so firmware/PUnit sees conservative values during transitions and final values after commit.
- Risks: concurrency is a major theme. When modesets are not allowed, the code falls back to lock-only behavior and merges against current register state to avoid underprogramming. Timeouts on PM demand completion are possible. `params.scalers = 7` is intentionally pessimistic, so this may overstate demand. Non-Type-C PHY counting is explicit and easy to misread.
- Study notes: the key design idea is two-phase programming. Pre-plane update uses max(old,new,current) values to stay safe while hardware is in transition; post-plane update narrows to max(new,current). Also note the two workarounds: `INTEL_DISPLAY_WA_14016740474` at init and polling on display version 20 (`Wa_14024400148` comment).

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pmdemand.h`
- Purpose: declaration surface for PM Demand initialization, state capture, atomic-check, and commit-phase hooks.
- Important symbols/configuration: init helpers, `intel_pmdemand_init_pmdemand_params`, port-clock/PHY update helpers, DBUF programming, and pre/post plane update hooks.
- Dependencies: forward declarations for display, encoder, atomic, plane, and global-state types.
- Integration role: lets the wider display atomic pipeline treat PM Demand as a first-class global state participant.
- Risks: header/implementation naming drift is visible in `intel_pmdemand_update_phys_mask(..., bool clear_bit)` while the implementation interprets the boolean as `set_bit`; callers likely follow implementation semantics, but the declaration name is misleading.
- Study notes: read together with `intel_pmdemand.c`; almost every exported function is part of the atomic sequencing contract.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pps.c`
- Purpose: full panel power sequencer management for eDP/LVDS-related hardware state, including VDD forcing, panel power on/off, backlight gating, delay initialization, register programming, VLV/BXT sequencer ownership, reset/reinit, and debugfs exposure.
- Important symbols/configuration: `intel_pps_lock/unlock`, `with_intel_pps_lock`, `intel_pps_vdd_{on,off}[_unlocked]`, `intel_pps_{on,off}[_unlocked]`, `intel_pps_backlight_{on,off,power}`, `pps_init_delays`, `pps_init_registers`, `wait_panel_*`, `vlv_*pps*` helpers, `intel_pps_init`, `intel_pps_init_late`, `intel_pps_encoder_reset`. Timing comes from BIOS registers, VBT, and spec maxima, then is converted into SW delays and HW register programming.
- Dependencies: MMIO access via PPS register helpers, power domains/wakerefs, DP connector/encoder state, VBT panel data, DPIO/PLL helpers on VLV/CHV, delayed workqueues, jiffies/ktime, and debugfs.
- Integration role: this is the synchronization layer that makes AUX transactions and panel sequencing safe. It mediates panel/VDD state during bring-up, runtime backlight control, suspend/resume recovery, and platform-specific port/PPS ownership changes.
- Risks: locking discipline is delicate. The code explicitly requires power-domain references to be acquired outside `pps.mutex`, then held while the mutex is taken. Unlocked entry points assume the caller already obeys that contract. VLV/CHV PPS stealing/detaching is especially subtle, and BIOS-inherited register state can leave VDD or mismatched delays behind. Many waits are timeout-based and hardware behavior is platform-specific.
- Study notes: useful reading order is `intel_pps_init()` -> `pps_initial_setup()` -> `pps_init_delays()` -> `pps_init_registers()` -> `pps_vdd_init()`, then the runtime paths for `intel_pps_vdd_on_unlocked()` and `intel_pps_on_unlocked()`. Delay selection uses `max(BIOS, VBT)` with spec fallback, then forces HW backlight delays to `1` because software waits manually.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pps.h`
- Purpose: public PPS API and locking macro definitions for the rest of i915 display code.
- Important symbols/configuration: `with_intel_pps_lock` macro, public VDD/panel/backlight operations, init/reset/setup helpers, VLV-specific pipe helpers, debugfs hookup, and `assert_pps_unlocked`.
- Dependencies: relies on forward declarations and the `ref_tracker` lock/wakeref pairing.
- Integration role: centralizes how callers enter PPS critical sections and invoke panel power sequencing operations.
- Risks: the `_unlocked` variants are intentionally low-level and require strict mutex/ordering discipline; misuse would be hard to debug because state spans MMIO bits, workqueues, and wakerefs.
- Study notes: the macro-based lock wrapper is important because it encodes the required power-domain get/put around the mutex.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pps_regs.h`
- Purpose: register and bitfield definitions for panel power sequencer MMIO blocks.
- Important symbols/configuration: base addresses `PPS_BASE`, `VLV_PPS_BASE`, `PCH_PPS_BASE`; register constructors like `PP_STATUS`, `PP_CONTROL`, `PP_ON_DELAYS`, `PP_OFF_DELAYS`, `PP_DIVISOR`; and field constants such as `PP_ON`, `PP_SEQUENCE_*`, `EDP_FORCE_VDD`, `EDP_BLC_ENABLE`, `PANEL_POWER_ON`, and delay masks.
- Dependencies: only `intel_display_reg_defs.h` for MMIO and field macros.
- Integration role: low-level ABI between `intel_pps.c` and display hardware; all sequencing/status logic in the implementation is expressed through these fields.
- Risks: some semantics vary by platform. Notably, power-cycle delay lives in `PP_CONTROL` (`BXT_POWER_CYCLE_DELAY_MASK`) on BXT/GLK/CNP+ style paths instead of `PP_DIVISOR`, and port select encoding differs between legacy/PCH/VLV.
- Study notes: pair this with `intel_pps_get_registers()` and `pps_init_registers()` in `intel_pps.c`; those functions show which fields are live on which platform families.
