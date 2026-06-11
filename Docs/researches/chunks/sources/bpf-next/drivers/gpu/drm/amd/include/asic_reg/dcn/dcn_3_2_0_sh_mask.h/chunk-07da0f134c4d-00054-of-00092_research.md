## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a partial slice of a pure register-field macro header. It defines `__SHIFT` and `_MASK` constants for DCN 3.2.0 PHY control registers, mostly for `C20_PHY_CR2_LANE1` RX-side blocks and the beginning of `C20_PHY_CR2_LANE2` TX-side blocks. The chunk starts mid-definition and ends mid-definition, so it should be treated as an incomplete view of one large bitfield map.

Important visible symbol groups:
- `C20_PHY_CR2_LANE1_DIG_ASIC_RX_OVRD_*`, `..._ASIC_RX_ASIC_*`: software override/value paths for RX reset, invert, data enable, request, low-power state, rate/width, DFE bypass, loopback, signal-detect thresholds, VCO config, EQ/DFE taps, and status handshakes.
- `C20_PHY_CR2_LANE1_DIG_RX_PWRCTL_*`: RX power-state programming for `P0`, `P0S`, `P1`, `P2`, plus power-up timing, enable bits, FSM status, and DCC/IQC gating controls.
- `C20_PHY_CR2_LANE1_DIG_RX_VCOCAL_*`, `..._RX_CDR_*`, `..._RX_DPLL_*`: VCO calibration, CDR tuning, frequency bounds, and related status observability.
- `C20_PHY_CR2_LANE1_DIG_RX_ADPTCTL_*`: adaptation engine configuration, thresholds, learning rates (`*_MU`), reset bits, CTLE/VGA/ATT/DFE status, SSM configuration, slicer/DAC offset control, and freeze/fast flags.
- `C20_PHY_CR2_LANE1_DIG_RX_STAT_*`: pattern match and statistics counters for scope/correlation/sample counting.
- `C20_PHY_CR2_LANE1_DIG_RX_IQC_*` and `...DIG_ANA_XF_RX_*`: analog-facing RX controls for AFE, slicer, IQ/IQC bypass/adjust, DAC/range selection, loopback, termination override, VCO override, signal-detect calibration, and analog status readback.
- `C20_PHY_CR2_LANE2_DIG_*`: the chunk then switches to lane 2, covering TX lane override inputs/outputs, TX ASIC-visible inputs, TX misc overrides, and TX power-state/timing control.

Dependencies and integration role:
- There is no executable logic here; all integration happens through C preprocessor consumers that compose register values using these bit positions and masks.
- The naming scheme encodes hardware block, lane, register, and field; driver code using MMIO/register-update helpers depends on these names being exact.
- This header is ABI-adjacent in the hardware sense: wrong values here mean wrong bit programming of the PHY.

Risks and things to verify:
- Reserved fields are everywhere (`RESERVED_*` masks/shifts); callers must avoid writing undefined bits unless the hardware sequence explicitly requires it.
- The chunk boundary truncates context at both ends, so the first `_ENB_MASK` line and the last `TX_PWRUP_TIME_4` definition are incomplete locally.
- A few naming anomalies are worth double-checking against the register spec before relying on them blindly, for example `...RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN...` and `...SSM_CFG_1__NUN_BIN_STEPS...`; these may be intentional, but they stand out.
- Because nearly every field is represented as a `SHIFT`/`MASK` pair, review code that uses only one half; mismatched shift/mask usage is an easy source of silent programming bugs.

Study notes:
- Read this file by register family, not linearly; the useful units are override path, power sequencing, calibration, adaptation, statistics, then analog front-end controls.
- The consistent pattern is “value field” plus “override enable field”; that is the key control model across RX/TX and digital/analog boundaries in this chunk.
- The adaptation/status blocks are especially important if you are tracing link training, equalization, or PHY bring-up issues.
