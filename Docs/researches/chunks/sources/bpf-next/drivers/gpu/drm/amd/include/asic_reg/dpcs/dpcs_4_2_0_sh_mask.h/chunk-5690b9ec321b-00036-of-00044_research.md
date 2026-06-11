## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DPCS 4.2.0 register bitfield header fragment. It defines C preprocessor `#define`s for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible content is data-only: no functions, structs, includes, or executable logic.

Important visible areas:

- `DPCSSYS_CR3_RAWLANEX_*`: lane/PHY PMA and PCS override/status fields for TX/RX request/reset, loopback, PMA data enable, RX adaptation, ATE overrides, MPLL loop selection, VCO/ref load overrides, and TX/RX control FSM status.
- `// addressBlock: dpcssys_cr4_rdpcstxcrind`: begins the CR4 indirect register block.
- `DPCSSYS_CR4_SUP_DIG_*`: supervisor digital controls for IDCODE, ref clock override, MPLLA/MPLLB divider and HDMI clock overrides, PLL enable/standby/frequency/SSC/FRACN fields, charge pump settings, RTUNE, bandgap/ref power-up timing, and analog override outputs.
- `DPCSSYS_CR4_SUP_ANA_*`: supervisor analog controls for prescaler, RTUNE, bandgap, MPLLA/MPLLB misc/override/ATB/control/reserved fields.
- `DPCSSYS_CR4_LANE0_DIG_*`: lane 0 ASIC/override TX/RX interface fields, TX power-state definitions for `P0`, `P0S`, `P1`, `P2`, TX timing registers, DCC DAC controls, TX clock alignment, LBERT, RX statistic/match/counter controls, and analog TX override/EQ/status fields.

Most masks are 16-bit-wide register masks expressed as `0x....L`. Several logical values are split across multiple registers, for example SSC peak/stepsize high and low fields, MPLL fractional quotient/remainder/denominator registers, and TX timing fields split across `_TIME_1` through `_TIME_4`.

Dependencies are purely preprocessor-level in this visible chunk. Consumers must combine these masks and shifts with register address definitions and MMIO/indirect-register access helpers elsewhere; those are not present here.

Integration role: this header supplies ABI-like hardware register layout constants for the AMD DRM driver. Code using these macros can read-modify-write hardware registers without hardcoding bit positions. The names encode block, lane, register, and field, so correctness depends on matching the exact ASIC generation and register block.

Risks and study notes:

- Many fields are override pairs, typically `*_OVRD_VAL` plus `*_OVRD_EN`; setting a value without its enable bit may have no effect, while setting enable bits incorrectly can force hardware state.
- Reserved masks are defined extensively. Driver writes should preserve reserved bits unless hardware documentation explicitly says otherwise.
- A few visible names contain apparent generated spelling quirks, such as `SHIFT_MASTER_LANE_ORVD_EN` and `ctr_rc_fiter`; consumers must use the generated spelling exactly.
- This is a partial chunk: the beginning and end are truncated, including an incomplete final macro line for `DPCSSYS_CR4_LANE0_DIG_ANA_TX_DCC_DAC_OVRD_OUT`. Do not treat the visible text as a standalone compilable header.
