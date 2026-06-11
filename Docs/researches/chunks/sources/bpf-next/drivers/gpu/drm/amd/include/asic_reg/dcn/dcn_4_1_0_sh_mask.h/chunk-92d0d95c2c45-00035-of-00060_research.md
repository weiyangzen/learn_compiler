## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register field mask/shift header. It defines C preprocessor constants for extracting or composing bitfields in display PHY/control registers, mostly 16-bit fields with `__SHIFT` and `__MASK` pairs. The visible region starts mid-definition and ends mid-definition, so this is only a partial view of the file.

Important symbol families visible:

- `DPCSSYS_CR0_LANEX_ANA_RX_*`: analog RX lane controls and measurement selectors, including ATB measurement, VDAC range, CDR/VCO/vreg controls.
- `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_*`: PCS transfer/interface fields for TX/RX requests, reset, rate, width, pstate, loopback, data enable, adaptation, equalization, and ATE override paths.
- `DPCSSYS_CR0_RAWLANEX_DIG_FSM_*`: lane FSM override/status/fast-calibration controls, including jump control, state monitoring, fast RX calibration/adaptation flags, CR locks, TX DCC status, and calibration phase offsets.
- `DPCSSYS_CR0_RAWLANEX_DIG_IRQ_CTL_*`: per-lane interrupt status, clear, and mask bitfields for RX/TX reset/request, rate/pstate, adaptation, lane mode, phase calibration, loopback, and DCC-on-demand events.
- `DPCSSYS_CR0_RAWLANEX_DIG_PMA_XF_*`: PMA-facing lane override/input/output controls for MPLL enables, TX/RX request/reset/data enable, RTUNE, MPHY PWM/async controls, and RX adaptation phase mapping.
- `DPCSSYS_CR1_SUP_DIG_*`: supervisor/common digital controls for ID codes, refclk overrides, MPLLA/MPLLB divider and HDMI clock overrides, PLL override inputs, SSC parameters, fractional-N fields, charge pump fields, ASIC input mirrors, RTUNE config/status, and power-up timing.
- `DPCSSYS_CR1_SUP_ANA_*`: supervisor analog controls for prescaler, RTUNE, bandgap, vref generation, pre-vreg, MPLLA/MPLLB analog controls, PLL override/reset/calibration, ATB measurement, vreg, output clock, lock, and PLL tuning fields.

The file has no functions, structs, includes, or executable logic in this chunk. Its important “API” is the macro naming convention:

```c
#define REGISTER__FIELD__SHIFT 0x...
#define REGISTER__FIELD_MASK   0x...
```

Consumers are expected to combine these with register read/write helpers elsewhere, typically by masking and shifting field values. Multi-bit fields use contiguous masks such as `0x00E0L`, while single-bit controls use masks like `0x0001L`. Many registers include explicit reserved masks, indicating the hardware layout is fully described even for unused bits.

Dependencies are implicit: this header depends on the C preprocessor and on external AMD display driver code knowing the matching register addresses and accessors. The visible chunk only provides bit positions and masks, not register offsets. The `L` suffix makes constants `long`, which matters for C integer typing but all visible masks fit in 16 bits.

Integration role: this is hardware ABI surface for the AMD DRM display stack. It lets driver code configure low-level DisplayPort/HDMI PHY behavior, PLLs, clocks, calibration flows, test/ATE paths, and interrupt handling without hard-coding raw bit numbers at call sites. Because these definitions mirror silicon register layouts, compatibility depends on exact correspondence with DCN 4.1.0 hardware documentation.

Risks and cautions:

- A wrong mask or shift can write the wrong hardware bit, potentially breaking link training, PLL lock, PHY reset sequencing, calibration, or interrupt handling.
- Many fields are override enables plus override values; setting an override-enable bit without the intended value can force hardware into test or nonstandard states.
- Reserved bits are explicitly named and masked; driver writes should preserve them unless hardware documentation says otherwise.
- CR0 and CR1 families describe different address blocks/lane/common scopes. Mixing similarly named fields across blocks would be easy because many MPLLA/MPLLB and RX/TX fields repeat with small naming differences.
- The chunk boundary cuts off the first and last macro, so any automated analysis should use the full file before validating completeness or generating derived tables.

Study notes: read this as a register map, not hand-written driver logic. Group by prefix first (`CR0_RAWLANEX_DIG_PCS_XF`, `CR0_RAWLANEX_DIG_FSM`, `CR1_SUP_DIG`, `CR1_SUP_ANA`), then by register comment. For each register, the mask/shift pairs define field width and placement; reserved masks show unused ranges. The repeated A/B PLL blocks are useful for comparing symmetry between `MPLLA` and `MPLLB`, while the override/status pairs show where software can force hardware behavior versus observe ASIC-provided state.
