# Chunk Research: chunk_936737be7085_0051

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 123771-126192

## Scope

This chunk is a generated AMD NBIO 6.1 register shift/mask header slice for `DWC_E12MP_PHY_X4_NS_X4_3` PHY register fields. It contains only C preprocessor constants and register comment markers. There are no functions, structs, typedefs, enums, inline helpers, storage objects, conditional blocks, or executable statements in this requested range.

The visible range contains 2,109 `#define` lines: 1,054 `__SHIFT` constants and 1,055 `_MASK` constants. It also contains 313 register comment markers. The chunk starts in the middle of `SUPX_DIG_MPLLB_SSC_SS_FREQ_0` with trailing masks only, and ends in the middle of `RAWCMNX_DIG_MEM_CMN2_B3_R28` with only the `__DATA__SHIFT` visible.

## APIs And Macro Surface

The exported API is the generated macro naming convention:

- `DWC_E12MP_PHY_X4_NS_X4_3_<REGISTER>__<FIELD>__SHIFT`: least-significant bit offset for a field.
- `DWC_E12MP_PHY_X4_NS_X4_3_<REGISTER>__<FIELD>_MASK`: bit mask for the field value in the register.
- Register comments such as `//DWC_E12MP_PHY_X4_NS_X4_3_LANEX_DIG_RX_CDR_CDR_CTL_0` group the following field macros by hardware register.

Major register families visible in this chunk:

- `SUPX_DIG_MPLLB_SSC_SS_FREQ_0/1`: tail of MPLLB spread-spectrum frequency fields, including `FREQ_CNT_INIT`, `FREQ_PK`, override bits, and reserved masks.
- `SUPX_ANA_MPLLA_*` and `SUPX_ANA_MPLLB_*`: supervisor analog MPLL A/B miscellaneous controls, override controls, and ATB measurement/override selectors. Fields include enable/calibration/reset override pairs, feedback clock enable, VREG measurement/override bits, amplitude/fine forcing, and ATB selection.
- `SUPX_ANA_RTUNE_*`, `SUPX_ANA_SWITCH_*`, `SUPX_ANA_BG`, and `SUPX_DIG_RTUNE_*`: RTUNE control/status, analog switch measurement controls, bandgap-related fields, and set/status values for RX, TXDN, and TXUP termination tuning.
- `LANEX_DIG_ASIC_*`: lane ASIC override inputs, ASIC input mirrors, and output/status maps for lane loopback, TX/RX reset/data/requests, P-state/rate/width, MPLLB selection, detect-RX request/result, TX cursor overrides, RX CDR/VCO load values, RX EQ fields, ACK/LOS/valid/adaptation status, and enable/override bits.
- `LANEX_DIG_TX_PWRCTL_*` and `LANEX_DIG_TX_LBERT_CTL`: TX power-state register maps for P0, P0S, P1, and P2, TX power-up timing registers, RX-detect/reset/serial-enable timing, FIFO bypass, and TX LBERT mode/pattern/error-trigger controls.
- `LANEX_DIG_RX_PWRCTL_*`, `LANEX_DIG_RX_VCOCAL_*`, `LANEX_DIG_RX_LBERT_*`, `LANEX_DIG_RX_CDR_*`, and `LANEX_DIG_RX_DPLL_*`: RX power-state maps for P0/P0S/P1/P2, RX power-up timing/control, VCO calibration controls/status/timing, LBERT control/error fields, CDR control/status, DPLL frequency, and DPLL frequency bounds.
- `LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status fields for ATT, VGA, CTLE, DFE taps, DFE VDAC offsets, slicer controls, error/bypass offsets, reset-adaptation controls, and adaptation enable/disable knobs.
- `LANEX_DIG_RX_STAT_*`: RX statistic and pattern matching controls, sample/load values, data masks, statistic counter enable/configuration, statistic counters 0-6, calibration comparator clock control, and extended match/stat control fields.
- `LANEX_DIG_ANA_*`: digital-to-analog override output maps for TX, TX termination, TX EQ, RX control/power/VCO, RX calibration, DAC control, AFE/CTLE/scope/slicer/IQ controls, analog signal-change enables, phase-adjust clocking, and analog status registers.
- `LANEX_ANA_*`: lane analog TX/RX measurement, override, ATB, VBOOST, termination-code, IBOOST, clock, miscellaneous, DCC, power, CDR/AFE, calibration mux, RX termination, slicer, and VREG controls.
- `RAWCMNX_DIG_MEM_CMN2_B<bank>_R<index>`: raw common memory windows with 16-bit `DATA` fields. This chunk covers all of banks B0, B1, and B2 R0-R31, plus B3 R0-R28 beginning at the end of the requested range.

Most registers are 16-bit maps. Many fields use full-width `0xFFFFL` `DATA` or value masks, while others split the 16-bit word into single-bit enables, paired value/override-enable bits, multi-bit tuning codes, timing counters, status fields, and reserved ranges.

## Control Flow

There is no runtime control flow. The range has no branches, loops, calls, register reads/writes, locking, or sequencing code.

The only ordering is generated register-map order:

1. Finish the previous MPLLB SSC frequency register.
2. Define supervisor MPLLA/MPLLB analog override and ATB fields.
3. Define supervisor RTUNE, analog switch, and bandgap/tuning fields.
4. Define lane digital ASIC override/input/output surfaces.
5. Define lane TX and RX power, calibration, CDR/DPLL, adaptation, LBERT, and statistic fields.
6. Define lane digital analog-interface fields and lane analog TX/RX control/measurement fields.
7. Define raw common memory bank data registers.

Any real programming sequence, polling loop, reset timing, read-modify-write behavior, write-one-to-clear behavior, or access arbitration is external to this header.

## State And Hardware Semantics

This chunk defines symbolic views of hardware register state, not software state. It has no direct data effects until included by code that combines the masks and shifts with register offsets and MMIO or indirect-register access helpers.

State categories visible in this range include:

- PLL and spread-spectrum state: MPLLB SSC frequency fields, MPLLA/MPLLB enable/calibrate/reset overrides, feedback clock enable, VCO/VREG measurement selectors, and ATB controls.
- RTUNE and termination state: RX/TXDN/TXUP set values and observed status, analog switch power/misc measurement controls, TX/RX termination-code overrides, and lane analog termination control fields.
- Lane ASIC state: TX/RX request/acknowledge handshakes, reset/data-enable/low-power/invert controls, P-state, rate, width, MPLLB selection, detect-RX signaling, loopback, CDR tracking/SSC, LOS thresholds, termination, and adaptation enable state.
- TX lane state: per-P-state analog/digital enable bits, TX power-up timings, RX-detect timings, serial enable/reset timings, LBERT pattern mode, TX EQ cursor override values, VBOOST, IBOOST, termination codes, DCC, and analog TX status/control fields.
- RX lane state: per-P-state LOS/AFE/clock/deserializer/CDR/VCO calibration enables, RX power-up timing and control, VCO calibration controls/status, CDR controls/status, DPLL frequency/bounds, LBERT error counters, adaptation/equalization settings, DFE/CTLE/VGA/ATT status, slicer controls, and statistic counters.
- Raw common memory state: `RAWCMNX_DIG_MEM_CMN2_B*` exposes opaque 16-bit data slots whose semantics are not visible from the field names alone.

## Dependencies

Visible and inferred dependencies:

- These macros depend on companion register offset/base-address definitions elsewhere in the AMDGPU ASIC register headers. This `_sh_mask.h` slice supplies field positions and masks, not actual register addresses.
- Downstream AMDGPU/NBIO code is expected to use these names with generated register access helpers or manual read-modify-write operations.
- The register prefix `DWC_E12MP_PHY_X4_NS_X4_3` and the `SUPX`, `LANEX`, and `RAWCMNX` namespaces imply an external hardware register database/generator. This chunk does not define reset values, legal encodings, access permissions, sticky semantics, side effects, or timing requirements.
- Correct use of the `RAWCMNX_DIG_MEM_CMN2_B*` data registers likely depends on an indirect memory/register window protocol outside this chunk.
- Correct lane programming depends on adjacent chunks for other lanes, common/supervisor register groups, and address-block definitions.

## Risks And Invariants

- Boundary risk: the chunk starts at line 123771 with only trailing `_MASK` definitions for `DWC_E12MP_PHY_X4_NS_X4_3_SUPX_DIG_MPLLB_SSC_SS_FREQ_0`; its register marker and matching `__SHIFT` definitions are before the requested range.
- Boundary risk: the chunk ends at line 126192 with `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN2_B3_R28__DATA__SHIFT`; the matching `DATA_MASK` is expected immediately after this range.
- Reserved fields are exposed as normal macros. Callers should preserve reserved bits unless the hardware programming guide explicitly requires fixed writes.
- Override registers frequently pair a value bit or value field with a separate `EN`, `OVRD_EN`, or `ovrd_*` bit. Setting only one half of a pair can silently leave hardware in normal mode or force stale values.
- Repeated MPLLA/MPLLB, TX/RX, ASIC/OVRD/ANA, and memory-bank naming patterns are easy to misuse. A wrong but plausible macro can compile while targeting the wrong field family.
- Multi-bit fields such as P-state, rate, width, tuning codes, DFE taps, CDR/VCO values, timing counters, cursor values, and raw memory data are not range-checked by the preprocessor macros.
- Full-width `DATA_MASK 0xFFFFL` and opaque `DATA` registers provide no semantic constraints in this header. Consumers must know valid values from hardware documentation or generated programming tables.
- Generated spelling is part of the API. Names such as `TXDN`, `TXUP`, `RTUNE`, `LANEX`, `SUPX`, and lower-case field fragments like `ovrd_*` should not be normalized in consumers unless all generated headers and offsets are updated together.

## Unresolved Cross-Chunk References

- Previous chunk should contain the start of `SUPX_DIG_MPLLB_SSC_SS_FREQ_0`, including its register comment and `__SHIFT` constants.
- Previous chunks likely contain earlier `SUPX_DIG_MPLLB_*` power, calibration, tuning, and SSC fields needed to understand the complete MPLLB supervisor block.
- Next chunk should complete `RAWCMNX_DIG_MEM_CMN2_B3_R28` with its `DATA_MASK`, continue B3 R29-R31, and likely continue into later raw common memory banks such as B4.
- Other chunks are required for register offsets, base-address macros, include guards, generator provenance, other lane/common PHY instances, reset/default values, access permissions, and actual NBIO register access sequences.
