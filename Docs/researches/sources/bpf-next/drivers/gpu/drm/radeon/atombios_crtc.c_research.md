# Research: sources/bpf-next/drivers/gpu/drm/radeon/atombios_crtc.c

Source group: `group-001772-671602e3b18f`
Grouped report: `Docs/researches/groups/group-001772-671602e3b18f_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/atombios_crtc.c`
- Purpose: AtomBIOS-backed CRTC programming for Radeon KMS. It handles mode timing, DPMS, overscan/scaler setup, PLL/spread-spectrum programming, framebuffer base programming, and helper registration for the DRM CRTC lifecycle.
- Important symbols:
  - `atombios_overscan_setup`, `atombios_scaler_setup`: map DRM scaling/TV mode state onto Atom command tables.
  - `atombios_crtc_dpms`: sequences enable/blank/memreq/vblank/LUT updates and recomputes PM clocks.
  - `atombios_set_crtc_dtd_timing`, `atombios_crtc_set_timing`: translate `drm_display_mode` into Atom timing parameter blocks.
  - `atombios_adjust_pll`, `atombios_crtc_prepare_pll`, `atombios_crtc_set_pll`, `atombios_crtc_program_pll`, `atombios_crtc_program_ss`: the core clock path, with many ASIC/table-version branches.
  - `dce4_crtc_do_set_base`, `avivo_crtc_do_set_base`: program scanout surface addresses, pixel format, tiling, LUT bypass, viewport, and pitch.
  - `radeon_atom_pick_pll`: family-specific PLL allocation/sharing policy across DP and non-DP outputs.
- Dependencies/configuration: heavy use of AtomBIOS command tables (`GetIndexIntoMasterTable`, `atom_execute_table`), Radeon ASIC family macros, DRM mode/FB types, VRAM BO pinning APIs, and register macros like `WREG32/RREG32`.
- Integration role: this is the CRTC-side counterpart to encoder/DP code. It consumes encoder-selected clocks/modes, picks or shares PLLs, programs hardware scanout state, and exposes `drm_crtc_helper_funcs`.
- Risks:
  - Extremely branchy family/table-version handling; unsupported revisions often degrade by logging and returning partial defaults.
  - PLL sharing/disabling logic is stateful; mistakes can blank another active CRTC.
  - `dce4_crtc_do_set_base`/`avivo_crtc_do_set_base` pin the target BO early; later format/tiling validation failures return immediately, which is a good place to inspect for pin-leak/error-path issues.
  - Precision-sensitive paths exist for deep-color and spread-spectrum math.
- Study notes: follow the modeset flow in order: `mode_fixup` -> `prepare_pll` -> `pick_pll` -> `mode_set` -> `set_base` -> encoder enable. The inline comments around legacy PLL bugs and DP/DCPLL selection are especially useful for architecture understanding.
