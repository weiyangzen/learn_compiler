## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 ASIC register bitfield mask/shift header. It defines preprocessor constants for register fields under `DPCSSYS_CR1_*` and the start of `DPCSSYS_CR2_*`, mostly 16-bit fields with `__SHIFT` and `_MASK` pairs. There is no executable logic here; consumers use these macros to compose, extract, or update MMIO/indirect-register values safely.

Important symbol groups visible:

- `DPCSSYS_CR1_LANEX_DIG_RX_STAT_*`: RX statistic pattern-match, sample-count, stat-count, calibration-comparator clock, and stop controls.
- `DPCSSYS_CR1_LANEX_DIG_MPHY_RX_*`: MPHY RX PWM, termination, and PWM clock stability controls.
- `DPCSSYS_CR1_LANEX_DIG_ANA_TX_*` and `ANA_RX_*`: analog TX/RX override, equalization, termination, DAC, slicer, scope, calibration, status, ATB measurement, VREG, CDR, and signal-detect fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_PCS_XF_*`: PCS-side TX/RX override/input/output handshakes, ATE overrides, lane number, adaptation, equalization, loopback, termination, phase calibration, and master MPLL loop fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_FSM_*`: FSM override/status, fast calibration/adaptation flags, common calibration status, lock bits, DCC status, OCLA enables, and update flags.
- `DPCSSYS_CR1_RAWLANEX_DIG_IRQ_CTL_*`: one-bit IRQ status/clear registers and IRQ mask fields for RX/TX reset/request/rate/pstate/adaptation/loopback/DCC events.
- `DPCSSYS_CR1_RAWLANEX_DIG_PMA_XF_*`: PMA-side lane/supervisor/TX/RX/MPHY/adaptation override fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX control FSM, clock, DCC/continuous-status, OCLA, loss-of-signal masking, and data-enable override fields.
- `DPCSSYS_CR2_SUP_DIG_*`: begins a second address block, including IDCODE, refclk overrides, MPLLA/MPLLB divider and HDMI clock overrides, PLL override inputs, SSC peak/stepsize fields, fractional-N fields, charge-pump overrides, supervisor overrides, prescaler, level overrides, and the beginning of `MPLLA_ASIC_IN_0`.

Dependencies are purely textual C preprocessor dependencies. This file likely pairs with address-definition headers and AMD GPU register access helpers that expect `REG__FIELD_MASK` and `REG__FIELD__SHIFT` naming. The visible constants use `L`-suffixed hex masks, so callers should treat them as integer bit masks and combine them with shifts rather than hard-coded bit numbers.

Integration role: this header is hardware ABI surface for the AMD DRM DCN backend. Driver code can reference these masks to program display PHY/link training, PLLs, RX/TX analog settings, finite-state-machine calibration, IRQ handling, and test/ATE paths for DCN 4.1.0 register blocks. Correctness depends on these constants matching the silicon register specification exactly.

Risks and caveats:

- The chunk starts mid-line (`ine ...`), so earlier context and header guards/includes are not visible.
- Many fields are override-enable/value pairs; writing a value bit without its matching `*_OVRD_EN` bit may have no effect, while setting override bits accidentally can bypass normal hardware control.
- Numerous reserved/NC fields are defined with masks. Driver code should avoid writing reserved bits unless a hardware spec explicitly requires it.
- Several related registers split wider values across multiple 16-bit fields, such as SSC peak/stepsize, pattern match values, and PLL fractional-N pieces. Callers must preserve ordering and width.
- Interrupt registers use separate status, clear, and mask fields. Confusing status bits with clear bits could drop events or leave interrupts asserted.
- Analog and PLL controls (`MPLLA`, `MPLLB`, CDR, VCO, DCC, VREG, term-code, EQ) are timing-sensitive hardware controls; misuse can affect link stability.

Study notes: read this as a register dictionary, not as logic. The naming pattern is the main structure: `REGISTER__FIELD__SHIFT` gives the bit offset, while `REGISTER__FIELD_MASK` gives the positioned mask. For any actual behavior, cross-reference the consumer code that uses these macros and the matching register-address header for this ASIC block.
