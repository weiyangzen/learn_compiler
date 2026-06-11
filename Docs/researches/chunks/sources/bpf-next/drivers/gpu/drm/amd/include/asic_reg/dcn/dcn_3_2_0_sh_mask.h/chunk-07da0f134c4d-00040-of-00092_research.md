## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `#define` constants for bit shifts and masks for many `C20_PHY_CR1_LANE1_DIG_*` registers, mostly lane-1 PHY TX/RX control, override, status, calibration, adaptation, and statistics fields.

Important symbol patterns:
- Every field generally has `__SHIFT` and `__MASK` macros, e.g. `...__TX_CLK_EN__SHIFT` with `...__TX_CLK_EN_MASK`.
- Masks are 16-bit-style values with `L` suffix, such as `0x0001L`, `0x7FFFL`, `0xFFFFL`.
- Register groups visible include:
  - TX ASIC input/output and override controls.
  - TX power states `P0`, `P0S`, `P1`, `P2`, power-up timings, status, DCC, LBERT, FIFO, clock alignment.
  - TX analog interface override/status/config registers, including termination, equalization, DCC calibration, VBOOST, MPLL clock enables, and analog CREG fields.
  - RX ASIC override/input/output controls, RX equalization override fields, signal detect, VCO/CDR, DFE taps, IQ, and miscellaneous override.
  - RX power states/timings/control/status, VCO calibration, CDR/DPLL, adaptation control, SSM, statistics counters, slicer and DCC offset fields.

Dependencies are entirely preprocessor-level. The visible code has no includes, functions, structs, or executable logic; consumers must include this header and combine these constants with register read/write helpers elsewhere. Integration is ABI/hardware-interface relevant: these constants encode the hardware register layout used by AMD display/PHY driver code, so correctness depends on exact bit positions and masks matching the silicon/register spec.

Risks:
- The chunk starts mid-token (`HY_CR1...`) and ends mid-prefix (`//C20_PHY_CR1_`), so this is not a standalone valid header excerpt.
- Copy/paste or generator mistakes are high impact. One visible suspicious naming inconsistency appears in `C20_PHY_CR1_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2`, where bit 0 is named `RX_P0_ANA_BLEEDER_EN` instead of `RX_P2_...`; this may be intentional silicon naming or a generated typo, but it deserves caution.
- Reserved masks are explicitly defined; writing nonzero reserved bits through broad masks could affect hardware behavior.
- Many override fields pair value bits with `*_OVRD_EN`; setting values without enable bits, or enabling stale values, can lead to hard-to-debug PHY state issues.

Study notes:
- Treat this file as register metadata, not business logic.
- When reading users of these macros, check that values are shifted with the matching `__SHIFT` and constrained by the matching `_MASK`.
- Pay attention to TX/RX symmetry: similar structures exist for TX and RX, but fields and widths differ.
- For hardware debugging, the most useful clusters here are power-state control/status, VCO/CDR calibration status, DFE/adaptation status, and LBERT/stat counter fields.
