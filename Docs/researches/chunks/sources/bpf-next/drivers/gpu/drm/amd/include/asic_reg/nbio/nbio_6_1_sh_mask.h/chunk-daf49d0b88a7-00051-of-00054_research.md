## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated AMDGPU NBIO 6.1 register field header. It contains C preprocessor constants for bitfield shifts and masks, primarily for `DWC_E12MP_PHY_X4_NS_X4_3_*` PCIe/PHY register blocks. The visible content is data definitions only: no functions, structs, includes, or executable logic appear in this chunk.

Important symbol pattern:

- `...__FIELD__SHIFT` gives the bit offset for a register field.
- `...__FIELD_MASK` gives the field mask, mostly 16-bit values with `L` suffix.
- Register groups are introduced by comments such as `//DWC_E12MP_PHY_X4_NS_X4_3_LANEX_DIG_ASIC_TX_OVRD_IN_0`.
- Most registers are 16-bit field layouts, commonly reserving upper bits via `RESERVED_*_MASK`.

Major visible register areas:

- `SUPX_DIG_MPLLB_*` and `SUPX_ANA_MPLLA/MPLLB_*`: MPLL power, spread-spectrum clocking, override, analog test bus, regulator, bandgap, and RTUNE controls.
- `LANEX_DIG_ASIC_*`: lane-level ASIC input/output and override definitions for TX/RX control, loopback, reset, rate, width, P-state, beacon, boost, equalization, ACK/status, LOS, and adaptation state.
- `LANEX_DIG_TX_PWRCTL_*` and `LANEX_DIG_RX_PWRCTL_*`: per-P-state TX/RX power sequencing controls and timing fields for `P0`, `P0S`, `P1`, and `P2`.
- `LANEX_DIG_RX_VCOCAL_*` and `LANEX_DIG_RX_CDR_*`: RX VCO calibration, CDR/DPLL control, bounds, status, and calibration timing.
- `LANEX_DIG_RX_ADPTCTL_*`: RX equalization/adaptation configuration and status for CTLE, VGA, ATT, DFE taps, slicer levels, and adaptation reset.
- `LANEX_DIG_RX_STAT_*`: pattern matching, sample/stat counters, statistic control, and calibration/comparator clock control.
- `LANEX_DIG_ANA_*` / `LANEX_ANA_*`: digital-to-analog override outputs and analog measurement/control fields for TX/RX power, termination, VBOOST, AFE, CTLE, scope, slicer, IQ phase, calibration DAC, ATB, and status.
- `RAWCMNX_DIG_MEM_CMN2_B*_R*`: raw common memory bank/register data fields, each exposed as full-width `DATA_MASK 0xFFFFL`.

Dependencies are implicit: driver code that programs AMD NBIO/PHY registers will include this header alongside corresponding address headers and register access helpers. These macros are meant to be consumed by bitfield composition/extraction helpers, direct mask/shift operations, or generated AMDGPU register programming tables.

Integration role: this file acts as an ABI-like hardware description layer between AMDGPU driver code and NBIO/PCIe PHY MMIO/register space. Correctness depends on exact bit positions matching hardware documentation; higher-level code should not duplicate these constants manually.

Risks and caveats:

- The chunk begins mid-definition (`PLL_COARSE_TUNE_VAL__SHIFT 0x0`) and ends mid-line at `...B3_R19__DATA_MASK`, so the full file context, guards, includes, and adjacent register definitions are not visible.
- Many fields are override, reset, calibration, and power-sequencing bits; incorrect use can destabilize link training, RX/TX calibration, or PCIe PHY power states.
- Reserved masks are exposed like normal fields. Driver code should avoid writing reserved bits unless the hardware programming sequence explicitly requires a full register value.
- Several similarly named override and ASIC input registers have shifted layouts, for example `*_TX_OVRD_IN_*` versus `*_TX_ASIC_IN_*`; copying field values between them without checking masks can silently misprogram hardware.
- The macros are generated and very repetitive; manual edits are high risk because a one-bit mask/shift error is hard to detect at compile time.

Study notes: read these definitions by register prefix first, then compare `_OVRD_IN`, `_ASIC_IN`, `_OVRD_OUT`, and analog status groups as separate interfaces. For code navigation, search for the full register stem rather than field names alone, since common field names such as `RESET`, `EN`, `RATE`, `DATA`, and `RESERVED_*` recur throughout the file.
