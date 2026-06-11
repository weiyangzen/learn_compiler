## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

Partial view of a generated AMD DPCS ASIC register bitfield header. This chunk defines `#define` constants for register field shifts and masks, mostly 16-bit register layouts, using the naming pattern:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

**Purpose:** provide compile-time bit positions and masks for AMD DRM display/PHY code to read, write, and compose DPCS control/status registers without hard-coded literals.

**Important visible register groups:**

- `DPCSSYS_CR0_LANEX_ANA_RX_*`: analog RX measurement, ATB, calibration, and reserved fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_*`: raw lane PCS TX/RX interface fields, including `PSTATE`, `RATE`, `WIDTH`, reset/request handshakes, override enables, async/data enable controls, loopback controls, and RX adaptation fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_FSM_*`: lane FSM control/status and fast-calibration flags, including `FSM_OVRD_CTL`, `STATUS_MON`, many `FAST_RX_*` booleans, lock bits, DCC flags, OCLA enables, and calibration status.
- `DPCSSYS_CR0_RAWLANEX_DIG_IRQ_CTL_*`: per-event IRQ status, clear, and mask bits for RX/TX reset/request, rate/pstate/adapt, lane mode, phase calibration, loopback, and DCC on-demand events.
- `DPCSSYS_CR0_RAWLANEX_DIG_PMA_XF_*`: PMA-side lane, TX/RX, supervisor, MPHY, RTUNE, and adaptation override/status fields.
- `DPCSSYS_CR1_SUP_DIG_*`: supervisor digital fields for IDCODE, refclk override, MPLLA/MPLLB divider/HDMI clocks, PLL override/ASIC inputs, fractional-N PLL values, charge-pump settings, RTUNE config/status, and clock/reset timing.
- `DPCSSYS_CR1_SUP_ANA_*`: supervisor analog fields for prescaler, RTUNE, bandgap, MPLLA/MPLLB analog controls, ATB measurement, PLL control, reserved/bypass controls.
- `DPCSSYS_CR1_SUP_DIG_MPLLA/MPLLB_MPLL_PWR_CTL_*`: MPLL power-control override, status, DAC range/output, timing, lock, calibration, and SSC spread type fields.
- Ends mid-definition at `DPCSSYS_CR1_SUP_DIG_ANA_MPLLA_OVRD_OUT_2__MPLLA_CP_INT_MASK`, so this is not a complete file view.

**Dependencies and integration role:** this header has no functions, types, includes, or runtime dependencies in the visible chunk. It is intended to be included by AMD GPU display driver code that performs MMIO/register programming. The constants are ABI/binary-tooling relevant because they encode hardware register layout; changing them changes emitted register values.

**Risks:**

- Most fields are raw hardware controls; incorrect masks/shifts can silently misprogram PHY clocks, PLLs, resets, IRQ masks, calibration, or lane state.
- Many registers have parallel `OVRD_VAL` / `OVRD_EN` fields; callers must set enable bits deliberately or value fields may be ignored.
- Reserved fields are explicitly masked; writes should preserve or avoid reserved bits unless hardware documentation says otherwise.
- Some names are duplicated structurally across CR0/CR1 and MPLLA/MPLLB; copy-paste mistakes are easy.
- The chunk begins and ends in the middle of the file, so include guards, surrounding address definitions, and later mask completion are not visible.

**Study notes:** read this as generated hardware metadata, not business logic. Focus on naming hierarchy: `DPCSSYS` subsystem, `CR0/CR1` channel/register block, `LANEX/SUP`, digital vs analog, then register and field. For driver call sites, verify that values are shifted before OR-ing with masks, and that read-modify-write paths preserve unrelated and reserved bits.
