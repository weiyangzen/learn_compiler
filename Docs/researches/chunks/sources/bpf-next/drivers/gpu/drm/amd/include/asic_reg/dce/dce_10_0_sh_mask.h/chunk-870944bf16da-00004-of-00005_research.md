## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`

Partial view of an ASIC register field-definition header for AMD DCE 10 display hardware. This chunk is entirely preprocessor data: `#define` pairs for bit `MASK` and `SHIFT`, used to pack/unpack MMIO register fields without hard-coded literals in driver logic. It is effectively part of the driver-to-hardware ABI surface: the numeric values here must exactly match the silicon register layout.

Important symbol families visible in this chunk:
- `PLL_*`, `VGA*_PPLL_*`, `DISPPLL_*`, `PPLL_*`: pixel/display PLL programming, lock detection, analog tuning, divider updates, and debug/readback.
- `UNIPHY_*`, `UNIPHY_TMDP_*`, `UNIPHY_PLL_*`: display PHY and transmitter tuning, including pre-emphasis, voltage swing, impedance calibration, spread-spectrum, BIST, and link test controls.
- `DPG_*`: display pipe arbitration, urgency/stutter/NB P-state/DPM watermarks; these are performance and power-management knobs.
- `AZALIA_*`, `GLOBAL_*`, `CORB_*`, `RIRB_*`, `OUTPUT_STREAM_DESCRIPTOR_*`: HD Audio controller, codec, stream-descriptor, DMA ring, and HDMI/DP audio sink capability fields.
- `BLND_*`, `WB_*`, `CNV_*`, `DCFE*`, `DC_HPD_*`, `DISP_INTERRUPT_STATUS*`: display blender, writeback/conversion, frontend clock/reset, hotplug detect, and interrupt-status plumbing.

Dependencies and integration role:
- This header depends on companion register-offset headers and on driver helpers/macros that apply `MASK`/`SHIFT` when reading or writing registers.
- It is meant to be included by low-level DRM/AMDGPU display code, especially clock, PHY, audio, HPD, writeback, and interrupt handling paths.
- The naming convention is systematic: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, which strongly suggests generated source from hardware register descriptions rather than handwritten code.

Risks and caveats:
- No type safety or semantic validation: callers can still write illegal bit combinations even when using the right macros.
- The header is extremely large and repetitive, so wrong-family macro selection is an easy maintenance bug, especially between near-duplicate `AZALIA_F0_*` and `AZALIA_F2_*` symbols or similarly named PLL blocks.
- Any mismatch between this header and the actual ASIC stepping would silently program wrong hardware bits.
- This is only a chunk; the file is truncated mid-definition (`DISP_INTERRUPT_STATUS_CONTINUE5__CRTC6_FORCE_COUNT_NOW_INTERRUPT_MASK...`), so include structure, guards, and remaining register groups are not visible here.

Study notes:
- Treat this file as a field dictionary, not logic.
- When tracing driver behavior, group symbols by hardware block first: PLL/PHY, DPG, Azalia, blender/writeback, HPD/interrupts.
- For code using these macros, look for the common pattern `(value << ...__SHIFT) & ...__MASK` on writes and `(reg & ...__MASK) >> ...__SHIFT` on reads.
- The duplicated F0/F2 Azalia sections likely correspond to different codec/function/end-point register spaces; that distinction matters when mapping call sites.
