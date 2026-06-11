## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

Partial generated-style AMD DCN 3.2.0 ASIC register shift/mask header. This chunk defines C preprocessor constants for bitfield extraction and construction for `C20_PHY_CR1_RAWLANEAON1_*` and `C20_PHY_CR1_RAWLANEAON2_*` PHY lane always-on digital registers. Each register field has paired `__SHIFT` and `_MASK` macros, mostly over 16-bit register values.

Important symbol families visible:

- TX calibration/DCC fields: `DIG_TX_MPLLA_*`, `DIG_TX_MPLLB_*`, `DIG_TX_DCC_*`, `DIG_TX_CAL_DONE`, `DIG_TX_CAL_BANK_SEL`, `DIG_TX_IN_0`.
- RX startup/continuous algorithm controls: `DIG_RX_STARTUP_CAL_ALGO_CTL_0/1`, `DIG_RX_STARTUP_ADAPT_ALGO_CTL_0`, `DIG_RX_CONT_ALGO_CTL`, `DIG_RX_FAST_FLAGS`.
- RX calibration and analog offset fields: `RX_VGEN_VDAC_OFST`, `RX_SIGDET_CAL`, `RX_REF_*_VDAC_OFST`, `RX_DFE_*_VDAC_OFST`, `RX_AFE_*_IDAC_OFST`, `RX_IQ_CAL*`.
- Banked calibration/adaptation state: repeated `_BANK_0` through `_BANK_3` DCC/IQ/calibration macros and `_BANK_0/_BANK_1` adaptation/tap offset macros.
- Override/input/output controls: `RX_OVRD_IN_0`, `RX_OVRD_OUT_0`, `RX_PMA_OVRD_OUT_0`, `RX_IN_0`, `RX_OUT_0`, plus TX override and lane mode controls.
- RAWLANEAON2 adds visible TX firmware/SRAM recovery/debug-related fields such as `TX_FW_STATES_*`, `TX_MEM_BREAKPOINT_2`, `TX_SRAM_REC_*`, and CCA wait/start counters.

Dependencies are purely preprocessor-level: no functions, structs, includes, or runtime logic are visible in this chunk. Integration is through AMDGPU/DCN register access code that likely combines these masks/shifts with register address macros from adjacent generated headers to read, write, or update specific hardware bitfields.

Risks and maintenance notes:

- These constants are hardware ABI: incorrect masks or shifts can silently misprogram PHY calibration, adaptation, power, signal-detect, or override behavior.
- Many macros are highly repetitive across lanes, banks, MPLL A/B, full/half rate, and RAWLANEAON1/2. Copy/paste or generator errors are plausible and hard to spot manually.
- Reserved masks are explicitly defined; callers should avoid writing reserved bits except through established register update helpers.
- The chunk begins and ends mid-file, including a truncated final macro name, so header guards, includes, register addresses, and later field definitions are not visible here.

Study notes: treat this file as generated register metadata rather than hand-authored logic. When tracing behavior, search for the exact register basename without `_MASK`/`__SHIFT`, then inspect the call site’s register access helper to see whether fields are shifted, masked, or preserved correctly.
