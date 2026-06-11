## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMD GPU register field mask/shift header for NBIO 6.1 PHY registers. The visible portion defines C preprocessor constants for `DWC_E12MP_PHY_X4_NS_X4_1` lane 1 and lane 2 fields, using paired `__SHIFT` and `_MASK` macros for 16-bit register fields.

Important symbols are all macro constants, with no functions or data structures visible. The main visible groups cover lane ASIC control, TX/RX override inputs and outputs, TX/RX power-state controls, power-up timing, LBERT test controls, RX VCO/CDR calibration and status, RX adaptation/equalization status, analog TX/RX override and measurement controls, and repeated lane 2 equivalents. Examples include `*_DIG_ASIC_TX_OVRD_IN_*`, `*_DIG_ASIC_RX_OVRD_IN_*`, `*_DIG_TX_PWRCTL_TX_PSTATE_*`, `*_DIG_RX_PWRCTL_RX_PSTATE_*`, `*_DIG_RX_VCOCAL_*`, `*_DIG_RX_ADPTCTL_*`, and `*_ANA_*`.

The configuration encoded here is low-level bit layout: field offsets such as `__RESET__SHIFT 0x0`, enable bits like `__EN_MASK`, multi-bit masks such as `__RATE_MASK`, `__PSTATE_MASK`, `__TX_MAIN_CURSOR_MASK`, and wide status/count fields like `__VCO_CNTR_FINAL_MASK`. Most masks fit 16-bit register widths and many `RESERVED_*` fields explicitly describe unused bit ranges.

No direct includes, types, or dependencies are visible in this chunk. Its integration role is as a hardware ABI/register-description layer consumed by AMDGPU/NBIO driver code that reads, writes, or composes register values. Correct use depends on matching these masks and shifts with corresponding register address definitions elsewhere, which are not present in this partial view.

Risks are typical for generated register headers: incorrect masks or shifts can silently program the wrong hardware bits; reserved fields must not be written casually; lane 1 and lane 2 definitions are highly repetitive but not always semantically identical, so copy-paste assumptions are unsafe. The chunk begins and ends mid-file, so include guards, license text, full lane coverage, and final macro completeness are not visible.

Study notes: treat this as authoritative bitfield metadata rather than executable logic. When tracing a register access, pair these `_MASK`/`__SHIFT` definitions with the matching register address macro from the companion NBIO register header, then verify whether the field belongs to override, ASIC input, ASIC output, analog control, calibration, or status before changing driver behavior.
