## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, almost entirely for C20 PHY CR1 lane digital/analog TX/RX control, override, status, calibration, adaptation, and interrupt registers. No executable logic appears here; the file is consumed by C code that composes or extracts hardware register fields.

Important symbol pattern:

- Each register block is introduced by a comment such as `//C20_PHY_CR1_LANEX_DIG_ASIC_RX_OVRD_IN_0`.
- Fields are emitted as paired macros:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Masks are 16-bit register-field constants with `L` suffix, for example `0x00FFL`, `0x8000L`, `0xFFFEL`.
- Most fields occupy a 16-bit register layout, with many explicit `RESERVED_*` masks.

Major visible register families:

- `C20_PHY_CR1_LANEX_DIG_ANA_XF_TX_ANA_*`: TX analog control registers, including boost, VREG, oscillator, MPLL clock enables, ring control, pull-up, current/bias, and slew override.
- `C20_PHY_CR1_LANEX_DIG_ASIC_RX_*`: RX ASIC-facing override/input/output registers for reset, invert, data enable, requests, low-power detect, pstate, rate, width, VCO load, CDR, signal detect, equalization, DFE taps, AFE settings, and status.
- `C20_PHY_CR1_LANEX_DIG_RX_PWRCTL_*`: RX power-state and timing controls for `P0`, `P0S`, `P1`, `P2`, power-up timings, clock enables, DCC control, and power state status.
- `C20_PHY_CR1_LANEX_DIG_RX_VCOCAL_*`: RX VCO calibration controls, timing, and status, including calibration resets, continuous calibration enable, frequency tune values, FSM state, counter final value, and calibration done flags.
- `C20_PHY_CR1_LANEX_DIG_RX_CDR_*` / `RX_DPLL_*`: clock-data recovery and DPLL frequency/gain/bounds fields.
- `C20_PHY_CR1_LANEX_DIG_RX_ADPTCTL_*`: RX adaptation controller configuration/status for CTLE, VGA, ATT, DFE taps, slicer levels, DCC offsets, SSM configuration, and adaptation reset.
- `C20_PHY_CR1_LANEX_DIG_RX_STAT_*`: RX statistic/match/sample/count controls and counters, including pattern masks, sample count done bits, statistic counter enables, freeze controls, and load values.
- `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_*`: RX analog crossover controls for power override, signal detect calibration, VCO override, calibration mux/DAC, AFE override, slicer controls, IQC bypass/data overrides, loopback, termination override, and analog status.
- `C20_PHY_CR1_RAWLANEX_DIG_TX_*`: raw-lane TX PCS/FW crossover controls, context config, lane number, loopback controls, request/ack handshakes, pstate/rate/MPLL controls, deskew/recal flags, and TX interrupt mask/enable/status/clear registers.

Dependencies and integration role:

- This header likely pairs with address-definition headers and AMD DRM register access helpers elsewhere. Visible macros only provide field positions and masks; they do not define register addresses or read/write helpers in this chunk.
- Callers are expected to use these constants for masking and shifting 16-bit PHY register values when programming AMD display/PHY hardware.
- The naming convention encodes hardware hierarchy: `C20_PHY_CR1`, lane/scoping component, functional block, register, then field.

Risks:

- These constants are hardware ABI: a wrong mask or shift can program the wrong PHY bit and cause display link instability, failed training, power sequencing bugs, or broken diagnostics.
- Reserved fields are explicitly represented; writers must preserve them unless hardware documentation says otherwise.
- Several registers use paired override value and override-enable fields. Setting a value without its `*_OVRD_EN` bit may have no effect; setting enable bits unintentionally can bypass firmware/ASIC-controlled behavior.
- The chunk begins mid-file and ends in a truncated macro name, so surrounding include guards, address macros, adjacent definitions, and final completeness cannot be assessed here.
- There is at least one suspicious naming inconsistency visible: `C20_PHY_CR1_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN_*` appears inside the `P2` block while neighboring fields use `RX_P2_*`. This may be generated from source data, but it is worth treating carefully before manual use.

Study notes:

- Read these definitions as register schemas, not algorithms.
- For any field, apply `(value & MASK) >> SHIFT` when decoding, and `((value << SHIFT) & MASK)` when encoding.
- Group names reveal hardware flow: ASIC/FW/PCS inputs and overrides feed TX/RX PHY control; status blocks report calibration, adaptation, CDR, and interrupt state.
- When modifying code that uses this file, prefer existing AMD DRM helper macros/functions for register field writes instead of open-coded shifts, because these generated masks are easy to misuse.
