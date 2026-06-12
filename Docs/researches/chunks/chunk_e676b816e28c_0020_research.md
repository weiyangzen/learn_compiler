# Chunk Research: chunk_e676b816e28c_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 46618-49120

## Scope

This chunk is a generated AMD DCN 3.1.4 register bitfield header slice. It contains only preprocessor constants: hardware register fields are exported as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` macro pairs. There are no C functions, structs, enums, storage definitions, local include directives, or executable statements in this range.

The visible line range contains 2102 `#define` statements: 1050 shift constants and 1052 mask constants. The two extra masks are caused by chunk boundaries: the range starts in the tail of `DP4_DP_GSP8_CNTL` masks and ends in the middle of `DSCC0_DSCC_PPS_CONFIG15` masks.

The chunk covers these generated register groups:

- Tail of DP4 GSP secondary-packet control, including `DP4_DP_GSP8_CNTL` tail masks and complete `DP4_DP_GSP9_CNTL`, `DP4_DP_GSP10_CNTL`, `DP4_DP_GSP11_CNTL`, `DP4_DP_GSP_EN_DB_STATUS`, and `DP4_DP_AUXLESS_ALPM_CNTL1` through `CNTL5`.
- `addressBlock: dce_dc_dcio_dcio_dispdec`, with DC generic clock selection, DCIO clock/reference controls, UNIPHY link inversion and channel crossbar fields, pinstraps, intercept state, pattern generator, genlock/swaplock pad controls, and DCIO soft reset fields.
- `addressBlock: dce_dc_dcio_dcio_chip_dispdec`, with GPIO mask/value/enable/status fields for generic GPIOs, DDC1 through DDC5, DDCVGA, genlock, HPD, power-sequencing pins, TX/RX/pullup enables, AUX pad controls, and AUX/I2C pad power-good status.
- `addressBlock: dce_dc_dcio_dcio_uniphy1_dispdec` through `dcio_uniphy4_dispdec`, each defining `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` single-field reserved masks.
- `addressBlock: dce_dc_pwrseq0_dispdec_pwrseq_dispdec` and `dce_dc_pwrseq1_dispdec_pwrseq_dispdec`, with duplicated panel power sequence, GPIO, delay, ref-div, backlight PWM, group lock, and spare fields.
- Start of DSC 0 definitions: `DSC_TOP0_*`, `DSCCIF0_*`, `DSCC0_DSCC_*`, interrupt/status fields, and `DSCC0_DSCC_PPS_CONFIG0` through the beginning of `PPS_CONFIG15`.

## APIs And Exports

The public API is the macro namespace consumed by DCN 3.1.4 display code and generic AMD register helper macros. This header supplies masks and shifts only; companion offset headers provide actual register addresses.

Important exported surfaces visible here:

- DP secondary-data/GSP control:
  - `DP4_DP_GSP9_CNTL`, `DP4_DP_GSP10_CNTL`, and `DP4_DP_GSP11_CNTL` define MSO enable fields, per-GSP enable bits, line-reference selection, idle/send/send-any-line controls, pending/active/deadline-missed status bits, and 16-bit line numbers.
  - `DP4_DP_GSP_EN_DB_STATUS` exposes double-buffer update pending bits for GSP0 through GSP11.
  - `DP4_DP_AUXLESS_ALPM_CNTL1` through `CNTL5` define AUX-less ALPM PHY sleep timing, wakeup/FEC scheduling, hardware mode state, frame/line counters, and wakeup interrupt status/clear fields.
- DCIO display control:
  - `DC_GENERICA` and `DC_GENERICB` select generic outputs and UNIPHY PLL-derived clock sources.
  - `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, `DC_PINSTRAPS`, `INTERCEPT_STATE`, `DCIO_PATTERN_GEN_*`, `DCIO_GSL_*`, and `DCIO_SOFT_RESET` expose control/status bits for clocks, straps, intercept states, pattern generation, genlock/swaplock pads, and resets of UNIPHY/DSYNC/PWRSEQ instances.
  - `UNIPHYA/B/C_LINK_CNTL` expose lane inversion fields; `UNIPHYA/B/C/D/E_CHANNEL_XBAR_CNTL` expose four per-channel source selectors.
- GPIO and AUX/DDC pads:
  - `DC_GPIO_GENERIC_*` exports mask, output value, output enable, and input/readback fields for generic GPIO A through G.
  - `DC_GPIO_DDC1_*` through `DC_GPIO_DDC5_*` and `DC_GPIO_DDCVGA_*` export clock/data mask, pull-down or pull-up control, receive-state, AUX pad mode, AUX polarity, hardware power-down enable, drive-strength, output value, output enable, and readback fields.
  - `DC_GPIO_GENLK_*` and `DC_GPIO_HPD_*` expose genlock/HSYNC/VSYNC/swaplock and HPD pad mask, enable, output, and readback fields.
  - `DC_GPIO_AUX_CTRL_0` through `CTRL_5`, `PHY_AUX_CNTL`, `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`, `DC_GPIO_TX12_EN`, and `AUXI2C_PAD_ALL_PWR_OK` describe AUX pad termination, drive tuning, slew, hysteresis, DP/DN swap, I2C pad mode, voltage enable, PHY power, and related pad-level controls.
- UNIPHY reserved control:
  - `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, and the equivalent `UNIPHY2`, `UNIPHY3`, and `UNIPHY4` blocks, each export a full 32-bit reserved field as one shift/mask pair.
- Panel power sequencing and backlight PWM:
  - `PWRSEQ0_*` and `PWRSEQ1_*` define the same API shape for two power-sequencer instances: GPIO power-seq enables, pin control and masks, panel target/state bits, power-up/down delays, reference divisors, PWM active fraction/period/enable controls, frame-start update recognition, lock/update-pending bits, and spare registers.
- Display Stream Compression:
  - `DSC_TOP0_DSC_TOP_CONTROL` and `DSC_TOP0_DSC_DEBUG_CONTROL` expose DSC enable, memory power, clock enable, and forced debug read controls.
  - `DSCCIF0_DSCCIF_CONFIG0/1` define DSCCIF bits-per-component, active flag, slice/chunk widths, and slice counts.
  - `DSCC0_DSCC_CONFIG0/1`, `DSCC0_DSCC_STATUS`, and `DSCC0_DSCC_INTERRUPT_CONTROL_STATUS` define DSCC slice topology, RC buffer model size, double-buffer pending status, rate-buffer overflow/underflow occurrence bits, RC-model overflow occurrence bits, and corresponding interrupt enables.
  - `DSCC0_DSCC_PPS_CONFIG0` through partial `PPS_CONFIG15` expose DSC PPS fields such as DSC version, PPS identifier, line buffer depth, bits per component, bits per pixel, VBR/simple/native format flags, chunk size, picture/slice geometry, delay/scale/BPG offsets, RC model/edge/quant/tgt offsets, buffer thresholds, and the beginning of range parameters.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated declaration order: comments name address blocks and registers, then each register's field shifts are listed before masks.

The hardware sequencing implied by the names is outside this header:

1. DP4 secondary-data/GSP macros are used by consumers that program packet send timing and poll pending/active/deadline status.
2. AUX-less ALPM macros imply a state machine around PHY sleep, wakeup, FEC enable, hardware-mode enable/status, frame/line scheduling, and interrupt clearing.
3. DCIO and GPIO macros support board/link bring-up flows where pads, AUX/DDC buses, HPD inputs, genlock/swaplock pads, and UNIPHY routing are configured before link training or display enable.
4. PWRSEQ0/PWRSEQ1 macros support panel/backlight power transitions, including delay programming, state polling, PWM enable, and double-buffered PWM group updates.
5. DSC/DSCC macros support compression configuration and monitoring, including programming PPS fields and handling overflow/underflow interrupts.

Any runtime ordering, locking, polling, delay insertion, interrupt acknowledgement, or register read/modify/write policy is implemented in display driver code that includes this header.

## State And Data Semantics

The constants describe 32-bit MMIO register fields. State represented by this chunk is hardware state, not C-owned mutable state.

Common patterns visible in the field definitions:

- Single-bit controls/status bits use masks such as `0x00000001L`, `0x00010000L`, `0x40000000L`, and `0x80000000L`.
- Packed multi-bit fields use byte, nibble, or halfword masks, for example 16-bit DP/GSP line numbers, 8-bit panel delay slots, 12-bit/16-bit DSC rate-control and geometry values, and packed per-pad drive/tuning fields.
- Full-register spare or reserved fields use `0xFFFFFFFFL`, including `DCIO_SPARE`, `PWRSEQ0_PWRSEQ_SPARE`, `PWRSEQ1_PWRSEQ_SPARE`, and every `DCIO_UNIPHY<N>_UNIPHY_MACRO_CNTL_RESERVED<M>` field.
- Repeated hardware instances are encoded in the macro prefix:
  - DP GSP indices in `GSP8` through `GSP11` and pending bits for `GSP0` through `GSP11`.
  - DDC/AUX pad indices 1 through 6, with DDC1 through DDC5 and DDCVGA visible as separate register groups.
  - HPD pins 1 through 6.
  - PWRSEQ instances 0 and 1, with nearly identical field layouts.
  - UNIPHY macro instances 1 through 4, each with 58 reserved control registers.
- Some fields are explicitly status or pending bits, such as `SEND_PENDING`, `SEND_ACTIVE`, `SEND_DEADLINE_MISSED`, `*_EN_DB_PENDING`, `ALPM_*_PENDING`, `PANEL_PWRSEQ_DONE`, `BL_PWM_GRP1_REG_UPDATE_PENDING`, `DSCC_DOUBLE_BUFFER_REG_UPDATE_PENDING`, and DSC rate-buffer overflow/underflow occurrence bits.
- Some fields are likely write-sensitive control bits, such as `DP_ALPM_WAKEUP_SEND`, `DP_ALPM_WAKEUP_INTERRUPT_CLEAR`, `DCIO_SOFT_RESET`, `PANEL_PWRSEQ_TARGET_STATE`, and PWM lock/update controls. The header does not encode access semantics.

## Dependencies And Integration

This header belongs to `drivers/gpu/drm/amd/include/asic_reg/dcn/` and follows AMDGPU's generated register convention:

- `_offset.h` headers provide register addresses.
- `_sh_mask.h` headers provide bit shifts and masks.
- Display code combines addresses, masks, and shifts through register helper macros to read, write, update, and decode MMIO fields.

Repository searches show `dcn_3_1_4_sh_mask.h` is included with `dcn_3_1_4_offset.h` by DCN 3.1.4 implementation files including:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`

The exact consumers of each macro in this chunk are not visible in the chunk itself. Similar macro names appear in other ASIC generation headers, so consumers may rely on cross-generation naming stability for shared register tables or helper macro expansion.

## Risks

- Generated register masks are high-impact data: an incorrect shift or mask compiles cleanly but can program the wrong hardware bit at runtime.
- This chunk starts and ends mid-register-group. `DP4_DP_GSP8_CNTL` lacks its preceding shift definitions in this chunk, and `DSCC0_DSCC_PPS_CONFIG15` lacks its remaining masks and any following PPS configuration fields here.
- Repeated blocks create generator-drift risk. PWRSEQ0 and PWRSEQ1 appear structurally identical; UNIPHY1 through UNIPHY4 reserved fields are mechanically repeated; DDC/AUX/HPD pad fields are index-repeated. A single per-instance deviation should be checked against hardware specs, not assumed to be a typo or valid variant.
- Many macros expose hardware-owned status and pending bits without access policy. Consumers must know which bits are read-only, write-one-to-clear, double-buffered, latched, or sampled at frame boundaries.
- ALPM, power sequencing, PWM lock/update, and DSC interrupt fields imply sequencing requirements. Misordered writes can cause missed wakeups, panel timing violations, stale PWM values, or missed/uncleared DSC error interrupts.
- `0x80000000L` and `0xFFFFFFFFL` masks use an `L` suffix. Linux-supported targets normally treat these as intended, but consumers should avoid signed arithmetic assumptions when combining masks.
- The UNIPHY reserved macros expose full-width fields. Even if available to code, writing reserved fields can be hardware-sensitive and should be limited to explicitly validated bring-up or workaround paths.
- DSC PPS fields are compact protocol data. Incorrect packing of bits-per-pixel, chunk size, geometry, RC thresholds, or range parameters may produce display corruption rather than an obvious driver error.

## Unresolved Cross-Chunk References

- Lines before 46618 contain the start of `DP4_DP_GSP8_CNTL`, including its register comment and shift definitions. This chunk only sees its final masks.
- Additional DP0 through DP4 GSP blocks, earlier DP4 packet controls, and any surrounding DP address-block context are outside this chunk.
- Base MMIO offsets for all visible masks are not present here; they must be resolved from `dcn_3_1_4_offset.h` and the corresponding generated register tables.
- Runtime register access helpers and call sites are outside this chunk. Inclusion sites identify DCN 3.1.4 DMUB, IRQ, and resource code as consumers, but this chunk does not show which macros are actively used.
- `DSCC0_DSCC_PPS_CONFIG15` continues beyond line 49120. The remaining `RANGE_MAX_QP0`, `RANGE_BPG_OFFSET0`, later range groups, and subsequent DSC PPS/RC configuration fields must be resolved in the next chunk.
- Later chunks likely continue DSC/DSCC definitions for additional PPS configuration registers and may also define duplicated DSC instances. The final merged report should reconcile whether this chunk covers only DSC instance 0 or the beginning of a repeated DSC instance sequence.
