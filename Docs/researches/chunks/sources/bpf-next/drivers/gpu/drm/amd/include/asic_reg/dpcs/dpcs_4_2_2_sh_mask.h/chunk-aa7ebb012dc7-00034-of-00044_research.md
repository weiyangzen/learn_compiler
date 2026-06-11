## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a preprocessor-only AMDGPU register bitfield header for DPCS 4.2.2. It defines `__SHIFT` and `_MASK` constants for 16-bit hardware register fields under `DPCSSYS_CR3_*`, used by driver register read/modify/write code to pack and extract fields safely.

Important visible symbol groups:

- `DPCSSYS_CR3_RAWAONLANE3_*` and `DPCSSYS_CR3_RAWAONLANEX_*`: lane RX/TX calibration and adaptation fields, including AFE/CTLE/DFE offsets, RX adaptation values, DCC calibration codes, signal detect config, VREF generation, lane transceiver mode, firmware config, MPLL disable/status, and fast-calibration flags.
- `DPCSSYS_CR3_SUPX_DIG_*`: supervisor/shared PHY control fields for refclk override, MPLLA/MPLLB clocking, HDMI/divider setup, SSC peak/stepsize, fractional-N parameters, charge pump controls, RTUNE, bandgap/ref power-up timing, and MPLL power-control status/timers.
- `DPCSSYS_CR3_SUPX_ANA_*`: analog-side prescaler, RTUNE, bandgap, MPLLA/MPLLB control, override, ATB, and reserved/debug controls.
- `DPCSSYS_CR3_LANEX_DIG_ASIC_*`: generic lane ASIC TX/RX input, override, loopback, EQ, CDR/VCO, and status fields.

Dependencies are implicit: this header likely pairs with an address/offset header and is consumed by AMD display/PHY code via register helper macros. The chunk itself has no functions, structs, includes, or executable logic.

Integration role is hardware ABI critical. These constants encode exact bit positions and masks for DisplayPort/HDMI PHY programming. Fields often appear as value/override-enable pairs, for example `*_OVRD_VAL` plus `*_OVRD_EN`, or ASIC input versus override input versions of the same signal.

Risks:

- The chunk begins mid-token with `define ...` rather than `#define`, so this view starts inside a macro line boundary and is not independently compilable.
- Reserved masks are abundant; driver code must preserve reserved bits during writes.
- Many fields are only 1-3 bits wide, while others span 10-16 bits; incorrect shift/mask pairing can silently corrupt adjacent hardware controls.
- MPLLA/MPLLB and lane3/laneX blocks are highly repetitive, increasing copy/paste or generated-header drift risk.
- Visible spelling inconsistencies such as `RX_SIGDEF_*` near signal-detect fields may be hardware-name/generated-name artifacts and should not be “cleaned up” casually.

Study notes: treat this file as generated register metadata, not hand-authored business logic. To use a field, mask the value to its field width, shift by `__SHIFT`, and preserve unrelated bits. The `LANEX`/`SUPX` names indicate generic indexed lane/supervisor register families, while `LANE3` names are lane-specific aliases or instances visible in this slice.
