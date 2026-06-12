# Chunk Research: chunk_7b491e1e31fc_0047

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 112572-115071

## Scope

This chunk is a generated AMD DCN 3.2.0 ASIC register shift/mask header section. It contains preprocessor constants for `C20_PHY_CR1_RAWLANEAON1_DIG_*` and `C20_PHY_CR1_RAWLANEAON2_DIG_*` PHY raw-lane always-on digital registers. There is no executable C code in this range.

The chunk contains 430 register comment blocks and 2070 `#define` entries: 1036 `__SHIFT` constants and 1034 `_MASK` constants. The visible register blocks cover the tail of RAWLANEAON1 TX calibration state, a large RAWLANEAON1 RX calibration/adaptation/control section, and the beginning and most of the analogous RAWLANEAON2 TX/RX section.

## APIs And Exposed Constants

The exported API is entirely compile-time preprocessor metadata. Each register block is introduced by a `//C20_PHY_...` comment and followed by constants named:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The values describe 16-bit register field layouts, with masks generally using `L`-suffixed hexadecimal literals such as `0x0001L`, `0x00FFL`, `0xFF00L`, or `0xFFFFL`.

Visible RAWLANEAON1 groups include:

- TX calibration completion and DCC code fields: `TX_MPLLB_CAL_DONE_BANK_0..3`, `TX_MPLLA_CAL_DONE`, `TX_MPLLB_CAL_DONE`, `TX_CAL_DONE`, `TX_DCC_CTRL_RANGE_CODE`, `TX_DCC_CODE`, `TX_DCC_DIFF_CODE`, `TX_DCC_CM_CODE`, `TX_CAL_BANK_SEL`, and `TX_IN_0`.
- RX startup, continuous, and fast flag controls: `RX_STARTUP_CAL_ALGO_CTL_0`, `RX_STARTUP_CAL_ALGO_CTL_1`, `RX_STARTUP_ADAPT_ALGO_CTL_0`, `RX_CONT_ALGO_CTL`, and `RX_FAST_FLAGS`.
- RX analog/calibration trim fields: VGEN, SIGDET, AFE RTRIM, reference VDAC offsets, DFE VDAC offsets, CTLE/VGA/BUF IDAC offsets, VDAC range select, IQ calibration limits/reset/adjustment, and RX DCC banked full/half data/bypass/phase fields.
- RX adaptation fields for banks 0 and 1: ATT, VGA, CTLE, DFE tap 1-5, detailed DFE tap1 offsets for DE/DO/EE/EO high/low phases, tap-valid bits, IQ, reference error, and adapt-done flags.
- RX/TX feedback and tuning controls: TX EQ direction polarity, TX pre divider, main/post threshold registers, `RX_ADPT_CTL_0..28`, IQ margin range, CDR detector/recovery, override input/output, SIGDET filter controls, PMA override output, and RX input/output status.

Visible RAWLANEAON2 groups start at `C20_PHY_CR1_RAWLANEAON2_DIG_TX_FW_STATES_0` and mirror much of the earlier lane content:

- TX firmware state, SRAM recovery, CCA wait/start counters, startup/continuous algorithm skip controls, fast flags, protection and lane mode override/input registers, init power-up done, TX override input, MPLLA/MPLLB DCC banked values, TX calibration done flags, DCC code output, bank select, and TX input.
- RX startup/continuous algorithm controls, fast flags, VGEN/SIGDET/AFE/reference/DFE setup trims, DCC calibration banks 0-3, DCC output codes, IQ calibration, adaptation banks 0 and 1, TX feedback thresholds, `RX_ADPT_CTL_0..28`, IQ margin, CDR controls, RX override input, and SIGDET enable/filter controls.

## Control Flow

There is no runtime control flow. The only structural flow is the generated ordering of register blocks:

1. Finish RAWLANEAON1 TX MPLLB calibration-done bank definitions.
2. Define RAWLANEAON1 aggregate TX done/DCC/input fields.
3. Define RAWLANEAON1 RX startup and continuous calibration skip/control fields.
4. Define RAWLANEAON1 RX trim, DCC, IQ, adaptation, threshold, CDR, override, and status fields.
5. Begin RAWLANEAON2 with TX firmware/state/recovery/control fields.
6. Define RAWLANEAON2 TX DCC/calibration/input fields.
7. Define RAWLANEAON2 RX calibration/adaptation/control fields through the start of `RX_SIGDET_FILT_CTL`.

Consumers are expected to combine the shift and mask constants with MMIO/register access helpers elsewhere in the driver. This chunk does not show those helpers.

## State Model

The constants describe hardware state rather than software-owned state. The state represented here is lane-local PHY state for `C20_PHY_CR1` raw lanes:

- Calibration completion state: `CAL_FULL_DONE`, `CAL_HALF_DONE`, aggregate `VAL`, and `RX_CAL_DONE`.
- Calibration selection and results: bank selectors, DCC control ranges, full/half rate common-mode and differential values, IQ calibration min/max/reset/adjust fields.
- Startup and continuous algorithm gating: many `SKIP_*` bits controlling which TX/RX calibration/adaptation algorithms are bypassed at startup or during continuous operation.
- Analog trim and offset state: VDAC/IDAC offset fields for RX reference, DFE, CTLE, VGA, AFE, buffer, and slicer paths.
- Adaptation output state: ATT/VGA/CTLE/DFE tap adaptation values, tap1 phase-specific offsets, IQ values, reference error values, and adapt-done status.
- Link/control override state: RX/TX disable, termination, signal detect, VREFGEN, TX high-power protection, lane mode, PMA output overrides, and RX signal-detect outputs.
- CDR state: detector enable/mode/disable-in-adapt controls and recovery time.

Most fields are packed into 16-bit masks. Common layouts include single-bit flags at low bits plus reserved high bits, paired 8-bit even/odd or full/half values, and full-register `VAL` fields using `0xFFFFL`.

## Dependencies

Visible dependencies are naming and generation conventions, not C include dependencies:

- Register names must correspond to address definitions in adjacent generated DCN 3.2.0 ASIC register headers, likely the matching offset/address header for `dcn_3_2_0`.
- Driver call sites depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` spelling used by AMD register-access macros.
- Hardware programming logic depends on the implied 16-bit field widths and reserved-bit masks. Reserved masks are exposed but should normally be preserved or avoided by consumers.
- RAWLANEAON1 and RAWLANEAON2 definitions are strongly patterned; consumers may index or select lanes by macro families generated in surrounding chunks.

## Risks

- This line range starts mid-series: preceding RAWLANEAON1 TX MPLLA/MPLLB DCC and MPLLA calibration-bank definitions are outside this chunk. Any per-file merge must reconcile this chunk with the previous one before describing the complete RAWLANEAON1 TX register sequence.
- This line range ends mid-register at `C20_PHY_CR1_RAWLANEAON2_DIG_RX_SIGDET_FILT_CTL`; the remaining mask lines and following RAWLANEAON2 RX output/PMA/input/status definitions are outside the chunk.
- The header appears generated. Manual edits risk breaking driver register programming because macro spelling, shift values, and masks are part of the driver ABI between generated headers and register helper code.
- Reserved fields are explicitly masked. Incorrect writes that include reserved bits can cause undefined hardware behavior; consumers should use field masks and preserve unrelated bits.
- Lane duplication increases copy/paste or generator drift risk. RAWLANEAON1 and RAWLANEAON2 mostly mirror one another, so any mismatch must be checked against the hardware source, not assumed to be an error from this chunk alone.
- The chunk has two more shift defines than mask defines because the selected line window is partial. This is consistent with boundary truncation, not necessarily a source defect.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete the RAWLANEAON1 TX DCC/calibration-bank sequence before `TX_MPLLB_CAL_DONE_BANK_0`.
- Next chunk: needed to complete `C20_PHY_CR1_RAWLANEAON2_DIG_RX_SIGDET_FILT_CTL` and continue the RAWLANEAON2 RX output/status definitions. The nearby following context also begins RAWLANEAON3, so the next chunk likely resolves the lane transition.
- Other generated headers: address/offset definitions for these registers are not in this chunk and are required to understand actual MMIO addresses.
- Driver users: no call sites are visible here, so the exact runtime paths that read/write these fields remain unresolved from this chunk alone.
