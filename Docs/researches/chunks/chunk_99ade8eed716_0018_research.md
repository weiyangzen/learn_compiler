# Chunk Research: chunk_99ade8eed716_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 42197-44716

## Scope

This chunk is a generated AMD DCN 3.1.5 register field header slice. It contains C preprocessor `#define` constants for bit shifts and bit masks, grouped by register comments and address-block comments. It does not define executable functions, structs, enums, or storage. Its API surface is the macro namespace consumed by AMDGPU display code to compose, mask, test, and extract MMIO register fields.

The chunk contains 2086 `#define` entries in the requested range. Each register field generally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

## Public Macro Surface

The first section continues DIO and DIG control fields:

- `DIO_MEM_PWR_CTRL` and `DIO_MEM_PWR_CTRL2` expose light-sleep disable/force bits for I2C and DP links A-G.
- `DIO_CLK_CNTL`, `DIO_CLK_CNTL2`, and `DIO_CLK_CNTL3` expose display, reference, SOCCLK, AFMT, TMDS, and SYMCLK gate-disable fields.
- `DIO_POWER_MANAGEMENT_CNTL` and `DIG_SOFT_RESET` expose DIO power-management reset/busy bits and FE/BE soft reset bits for DIGA-DIGG.
- `DIO_HDMI_RXSTATUS_TIMER_CONTROL`, `DIO_PSP_INTERRUPT_CLEAR`, `DIO_GENERIC_INTERRUPT_MESSAGE`, `DIO_GENERIC_INTERRUPT_CLEAR`, and `DIO_LINKA_CNTL` through `DIO_LINKF_CNTL` expose HDMI status timer, interrupt, and link enable/data-toggle fields.

The `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec` address block defines `DC_PERFMON18_*` masks:

- `DC_PERFMON18_PERFCOUNTER_CNTL`, `CNTL2`, and `STATE` define eight performance-counter compare/offset/enable/state fields.
- `DC_PERFMON18_PERFMON_CNTL` and `CNTL2` define perfmon state, report count, counter-off interrupt control, clock enable, and run start/stop selectors.
- `DC_PERFMON18_PERFMON_CVALUE_INT_MISC`, `CVALUE_LOW`, `HI`, and `LOW` define interrupt status/ack fields and readback value fields.

The `dce_dc_dcio_dcio_dispdec` address block defines DCIO, generic clock, UNIPHY, GSL, strap, intercept, and soft-reset masks:

- `DC_GENERICA` and `DC_GENERICB` configure generic output enables and UNIPHY clock selector fields.
- `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, and `DCIO_WRCMD_DELAY` expose DCIO test/gate fields, reference output selectors, and UNIPHY write-command delay.
- `UNIPHYA` through `UNIPHYE` link and channel-xbar registers expose per-channel inversion, link power-sequencer selection, and channel source fields.
- `DC_PINSTRAPS`, `INTERCEPT_STATE`, `DCIO_BL_PWM_FRAME_START_DISP_SEL`, `DCIO_GSL_GENLK_PAD_CNTL`, `DCIO_GSL_SWAPLOCK_PAD_CNTL`, and `DCIO_SOFT_RESET` expose strap, intercept, frame-start selection, genlock/swaplock GSL, and UNIPHY/DSYNC/PWRSEQ reset bits.

The `dce_dc_dcio_dcio_chip_dispdec` address block defines GPIO, DDC/AUX, HPD, panel power sequencing glue, and pad-strength masks:

- `DC_GPIO_GENERIC_MASK`, `A`, `EN`, and `Y` cover generic GPIO A-G mask, pull-down-disable, receive, output, enable, and sampled-value fields.
- `DC_GPIO_DDC1` through `DC_GPIO_DDC5`, plus `DC_GPIO_DDCVGA`, expose DDC clock/data mask, receive, pull-down, AUX pad mode/polarity, hardware pull-down allowance, drive strength, output, enable, and sampled-value fields.
- `DC_GPIO_GENLK_*` exposes genlock clock/vsync and swaplock A/B mask, pull, receive, output, enable, and sampled-value fields.
- `DC_GPIO_HPD_*` exposes HPD1-HPD6 mask, pull-down disable, receive, output, enable, pad spare/schmitt/slew controls, and sampled-value fields.
- `DC_GPIO_PWRSEQ0_EN`, `DC_GPIO_PWRSEQ1_EN`, `DC_GPIO_TX12_EN`, `DC_GPIO_RXEN`, and `DC_GPIO_PULLUPEN` expose GPIO routing controls for backlight/panel sequencing, TX12, RX enable, and pull-up enable.
- `DC_GPIO_PAD_STRENGTH_1`, `DC_GPIO_PAD_STRENGTH_2`, `PHY_AUX_CNTL`, and `DC_GPIO_AUX_CTRL_0` through `DC_GPIO_AUX_CTRL_5` expose pad drive strength, AUX wake/RX selection, AUX termination, swap, hysteresis, control, voltage/output tuning, and DDC I2C mode/control bits.
- `AUXI2C_PAD_ALL_PWR_OK` exposes all-power-good status bits for AUX/I2C PHY1-PHY6.

The `dce_dc_dcio_dcio_uniphy0_dispdec` through `dce_dc_dcio_dcio_uniphy4_dispdec` address blocks define reserved full-width macro-control windows:

- For each of UNIPHY0, UNIPHY1, UNIPHY2, UNIPHY3, and UNIPHY4, registers `DCIO_UNIPHY<N>_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` are present.
- Each reserved register has a single field `UNIPHY_MACRO_CNTL_RESERVED` with shift `0x0` and mask `0xFFFFFFFFL`.

The `dce_dc_pwrseq0_dispdec_pwrseq_dispdec` address block defines PWRSEQ0 panel and backlight fields:

- `PWRSEQ0_DC_GPIO_PWRSEQ_EN`, `CTRL`, `MASK`, and `A_Y` expose VARY_BL, DIGON, and BLON GPIO enable, TX12/RX/pull-up, drive strength, mask, pull-down, receive, output, and sampled-value fields.
- `PWRSEQ0_PANEL_PWRSEQ_CNTL` and `STATE` expose panel power-sequencer enable, target state, sync/digon/blon controls and overrides, polarity, current state, done, and state code fields.
- `PWRSEQ0_PANEL_PWRSEQ_DELAY1`, `DELAY2`, `REF_DIV1`, `REF_DIV2`, `BL_PWM_CNTL`, `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, `BL_PWM_GRP1_REG_LOCK`, and `PWRSEQ_SPARE` expose delay timers, reference dividers, PWM active count/period/update/override/lock fields, and a full-width spare field.

The final lines begin the `dce_dc_pwrseq1_dispdec_pwrseq_dispdec` address block with `PWRSEQ1_DC_GPIO_PWRSEQ_EN`. The line range ends before that register group's masks are complete.

## Control Flow

There is no runtime control flow in this chunk. The relevant compile-time flow is header inclusion and macro substitution:

1. A consumer includes this ASIC register mask header, typically together with corresponding register-address headers and AMD display register helper macros.
2. Consumer code references a `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` pair.
3. Register helper macros or inline code use the shift/mask constants to prepare field values, clear field bits, extract field values, or acknowledge/status-test bits.

Because the header is declarative, ordering is mostly organizational. Address-block comments create human-readable group boundaries but have no preprocessor effect.

## State Model

This chunk defines no C objects and stores no state. It describes hardware-visible state by naming MMIO register fields. State represented by these macros includes:

- Clock and memory power gating state for DIO, DIG, AFMT, TMDS, SYMCLK, and DCIO domains.
- Soft-reset state for DIG FE/BE blocks, UNIPHY/DSYNC blocks, and power sequencers.
- Interrupt status/ack/mask state for DIO and DC_PERFMON18.
- Performance-monitor counter configuration and readback state.
- GPIO pad state for generic pins, DDC/AUX pads, HPD pins, genlock/swaplock pins, and panel power-sequence pins.
- UNIPHY reserved macro-control state represented as opaque 32-bit fields.
- Panel power-sequencer, backlight PWM, delay, and register-lock state for PWRSEQ0.

Most masks are single-bit or compact bitfields. Some fields are full-width masks such as `0xFFFFFFFFL`, and some use high bits such as `0x80000000L`; consumers must use unsigned or sufficiently wide arithmetic when combining them.

## Dependencies

This chunk depends on consumers following the naming convention generated for AMD ASIC register headers. It does not include other headers or reference C symbols directly, but it is coupled to:

- Matching register address definitions for the same DCN 3.1.5 blocks, likely in adjacent `*_offset.h` or register header files.
- AMDGPU display register access helpers that expect `__SHIFT` and `_MASK` suffixes.
- Hardware documentation or generated register database that defines the actual field positions and reset semantics.
- Neighboring chunks in this same oversized file for include guards, earlier/later register groups, and completion of the PWRSEQ1 block started at the end of this range.

## Risks And Edge Cases

- The line range starts at a register group boundary but not at the whole file boundary, so include guards, file-level generation provenance, and preceding address blocks are outside this chunk.
- The range ends inside `PWRSEQ1_DC_GPIO_PWRSEQ_EN`; only the beginning of that register group is visible. Any merged report must use following chunks to complete PWRSEQ1.
- Macro names are globally visible after inclusion. Any manual additions with the same generated names would collide at preprocess time.
- High-bit masks such as `0x80000000L` can be signed on ABIs where `long` is 32-bit; Linux code usually handles these constants in unsigned register-sized contexts, but careless signed comparisons or shifts could be brittle.
- Reserved UNIPHY macro-control registers expose full-width writable-looking masks, but the semantic safety of writes is not represented here. Consumers need hardware-specific constraints before using reserved fields.
- The header does not encode access type, reset value, side effects, write-one-to-clear behavior, or required programming sequences. Those semantics must come from register documentation and driver code.
- Repeated structures across DDC1-DDC5, HPD1-HPD6, UNIPHY0-4, and PWRSEQ instances make generator drift or copy/paste mismatch plausible; validation should compare generated masks against the authoritative register database rather than infer correctness from repetition.

## Unresolved Cross-Chunk References

- File-level include guard, license, generation metadata, and earlier address blocks are outside this chunk.
- Consumers of these macros are not visible in this header slice; cross-references to register-access helper usage must be researched in AMDGPU display source files.
- Matching register offsets for all named registers are outside this chunk and must be paired from companion offset/register headers.
- `PWRSEQ1_DC_GPIO_PWRSEQ_EN` begins at line 44714 and continues after line 44716, so PWRSEQ1 analysis is incomplete in this chunk.
- The preceding chunk likely defines earlier DIO/DCIO/DC_PERFMON blocks and may establish whether this chunk is part of a repeated generated sequence.
