# Chunk Research: chunk_2eb78debf6be_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`

Line range: 22127-24619

## Scope

This chunk is a generated-style AMD DCN 3.0.3 register bitfield header segment. It contains only preprocessor constants, mostly paired `__SHIFT` and `_MASK` definitions for hardware register fields. There are no functions, structs, runtime branches, or data objects in this range; the API surface is the macro namespace consumed by AMD display driver code that programs or reads DCN registers.

The slice begins in the middle of `DC_GPIO_PULLUPEN` field definitions and ends at the first shift macro for `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1`, so both edges depend on adjacent chunks for complete register coverage.

## APIs and Register Field Groups

- `DC_GPIO_PULLUPEN` continuation at lines 22127-22159 defines pull-up enable field shifts and masks for generic GPIO pins D-G, HSYNCA, VSYNCA, HPD1-HPD6, BLON, DIGON, and ENA_BL. The earlier generic A-C shift definitions are outside this chunk, while their masks are visible here.
- `DC_GPIO_AUX_CTRL_3` through `DC_GPIO_AUX_CTRL_5` at lines 22160-22258 expose AUX/DDC pad tuning fields: AUX termination enable, DP/DN swap, hysteresis tuning, 4-bit AUX control nibbles, VOD tuning, DDC pad I2C mode, 1.2V enable, and pad I2C control bits for six channels.
- `AUXI2C_PAD_ALL_PWR_OK` at lines 22259-22273 provides one-bit power-good status fields for AUX/I2C PHY1-PHY6.
- DSC instance 0 register masks begin at line 22274. `DSC_TOP0_*`, `DSCCIF0_*`, and `DSCC0_*` define clock/debug controls, DSCC input-interface configuration, compression controls, interrupt/status fields, PPS programming fields, memory power control, error counters, rate-buffer fullness counters, and debug bus selection.
- `DC_PERFMON12_*` at lines 22670-22807 defines performance counter programming and state for the DSC0 perfmon block, including counter enable/reset/start/stop, event selector/mux fields, state fields, and counter value high/low fields.
- DSC instance 1 mirrors the instance 0 API from lines 22808-23192 via `DSC_TOP1_*`, `DSCCIF1_*`, and `DSCC1_*` macros, with the same PPS, interrupt, memory-power, error, rate-buffer, and status concepts under instance-specific macro prefixes.
- `DC_PERFMON13_*` at lines 23193-23330 mirrors perfmon controls for the DSC1 perfmon block.
- DWB top/writeback registers at lines 23331-23459 expose clock enable, memory power state, flow-control mode/window/source sizing, update control, CRC control/mask/value fields, output format/destination, MMHUBBUB backpressure counting, host read control, overflow status/counter, and soft reset.
- `DC_PERFMON14_*` at lines 23460-23597 provides the same perfmon control/value API pattern for the DWB perfmon block.
- DWB color-processing registers at lines 23598-24137 define HDR multiplier, gamut-remap mode and coefficient format, two 3x3 remap coefficient banks, output gamma (`DWB_OGAM_*`) control/index/data/LUT-control fields, and OGAM RAM A/RAM B piecewise region programming. The region macros cover pairs 0-1 through 32-33 for both RAM A and RAM B, each packing a LUT offset and segment count for two adjacent regions into one register.
- `MPCC0_*` and `MPCC1_*` at lines 24138-24303 define MPC composition plane controls for two MPCC instances: top/bottom mux selection, OPP id, alpha/blending/mode controls, stereo-mix controls, update-lock selection, top/bottom gains, background color components, OGAM memory power controls, and idle/busy/disabled status fields.
- `MPCC_OGAM0_*` at lines 24304-24619 begins shared MPCC output-gamma controls: mode/select/current status, LUT index/data/control, RAM A start/slope/base/end/offset fields, RAM A region pairs 0-1 through 32-33, RAM B start/slope/base/end/offset fields, and the start of RAM B region pair 0-1.

## Control Flow

There is no executable control flow in this chunk. Driver code includes this header and uses the constants in register accessor macros or helpers elsewhere. The implicit flow is:

1. A caller chooses a register field macro pair by hardware block and instance prefix.
2. The caller shifts a field value by the `__SHIFT` constant and masks it with the `_MASK` constant, or extracts a field using the same metadata.
3. The resulting value is written to or read from the hardware register address defined in a companion address header.

Repeated macro families encode hardware sequencing expectations but do not implement them. For example, DWB and MPCC OGAM programming likely uses LUT index/data/control macros followed by RAM A/B region programming, but this chunk only provides field coordinates.

## State

The state represented here is hardware register state, not C storage:

- GPIO/AUX/DDC electrical state: pull-up enables, AUX termination/swap/tuning, DDC pad mode, and PHY power-good status.
- DSC compressor state: clock/debug enablement, DSCC input format, picture/slice/PPS parameters, interrupt status/enables, memory-power controls, error statistics, and rate-control buffer fullness.
- Perfmon state: counter programming, event select, counter state, and accumulated counter values for perfmon blocks 12-14.
- DWB state: writeback clocking, memory power, frame-capture flow control, source/window dimensions, CRC values, output routing, host-read/overflow status, color remap, and OGAM LUT/region data.
- MPCC state: layer selection, alpha/multiplication/blending configuration, stereo-mix configuration, gain/background values, memory power state, status bits, and output-gamma LUT/region metadata.

All state widths are encoded by masks. Many fields are single-bit flags; wider fields include pixel dimensions, PPS bitfields, event selectors, counter values, gamut coefficients, gamma start/base/slope/offset fields, and LUT region offset/segment fields.

## Dependencies

- This file depends on the broader AMDGPU DCN register-header convention: companion headers provide register addresses, and driver code uses these `__SHIFT`/`_MASK` macros through register read/write helpers.
- Macro names depend on stable generated naming conventions: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers typically build field tables or `REG_FIELD`-style initializers from those exact names.
- Register families depend on hardware block topology visible in comments: DSC0/DSC1, DSCCIF0/1, DSCC0/1, DC_PERFMON12/13/14, DWB, MPCC0/1, and MPCC_OGAM0.
- Repeated RAM-region macros depend on adjacent pairs using the same bit layout: lower region LUT offset at bits 0-8, lower region segment count at bits 12-14, upper region LUT offset at bits 16-24, and upper region segment count at bits 28-30.
- The chunk is not self-contained for `DC_GPIO_PULLUPEN` or `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1`; complete macro pairs for those registers require neighboring chunks.

## Risks

- Because these are raw hardware bitfield constants, incorrect masks or shifts can silently program wrong register bits. Risks include display link failures, AUX/DDC electrical misconfiguration, DSC compression errors, bad writeback output, incorrect color conversion/gamma, perfmon misreads, or MPCC blend/status errors.
- The repeated DSC0/DSC1, perfmon, DWB OGAM, and MPCC OGAM macro patterns are easy to mechanically copy with an incorrect instance prefix or channel suffix. Consumer tables must avoid mixing instance 0 and instance 1 fields.
- Some registers expose status and interrupt bits next to enable bits in the same register family, especially DSCC interrupt/status and DWB overflow/status fields. Callers need the register semantics from hardware documentation or driver code before deciding whether writes clear status bits.
- Multi-field masks often reserve gaps between fields. Callers should not infer contiguous payload layouts beyond the explicit masks.
- The line range starts and ends mid-register-family. A report or generated parser that treats this chunk as a complete source-file view would miss earlier `DC_GPIO_PULLUPEN` definitions and later `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_*` definitions.

## Unresolved Cross-Chunk References

- `DC_GPIO_PULLUPEN` is incomplete at the start of this chunk. Earlier lines likely contain the register comment and shift macros for `DC_GPIO_GENERICA_PU_EN`, `DC_GPIO_GENERICB_PU_EN`, and `DC_GPIO_GENERICC_PU_EN`.
- Companion register address definitions are outside this file or outside this chunk. This chunk only defines field positions and masks, not register offsets.
- Driver consumers for these macros are outside the chunk. The actual programming order for DSC PPS setup, DWB capture/output, OGAM LUT programming, MPCC composition, and perfmon sampling must be verified in implementation files.
- `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1` begins at line 24618 and only its region0 LUT offset shift is visible at line 24619. Its remaining shifts/masks and subsequent RAMB region pairs are in the next chunk.
- Higher MPCC or MPCC_OGAM instances, if present for this ASIC, are not visible here; this chunk covers MPCC0/1 and MPCC_OGAM0 only.
