# Chunk Research: chunk_5e0c10028c78_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 9648-12071

## Scope

This chunk is a generated-style register bitfield mask/shift section for AMD DCE 12.0 display hardware. It contains only preprocessor macros: each register block is introduced by a `//REGISTER_NAME` comment and followed by paired `__SHIFT` and `_MASK` defines for fields inside that register. There are no functions, structs, enums, executable statements, or include directives in this range.

The visible hardware areas are UNIPHY/DCIO impedance calibration and low-power link control, DPCS TX/RX interrupt status, DCIO semaphores, a large GPIO pad block, DVO/I2C/I2S/SPDIF/AUX electrical controls, DAC/DPHY reserved macro registers, DisplayPort receiver AUX registers, and DisplayPort receiver DPHY link-training/error/deskew registers. The range ends in the middle of `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS`; only its first three shift macros are visible here.

## APIs And Register Surfaces

- The exported API surface is the macro namespace consumed by AMDGPU/DC display register access helpers. Callers can combine a field value with `*_SHIFT` and `*_MASK` to read, write, or update specific bits in memory-mapped display-controller registers.
- Lines 9648-9704 complete part of the UNIPHY impedance-calibration family: `UNIPHY_IMPCAL_PSW_CD`, `UNIPHY_IMPCAL_LINKE`, `UNIPHY_IMPCAL_LINKF`, `DCIO_IMPCAL_CNTL_EF`, and `UNIPHY_IMPCAL_PSW_EF`. Fields cover calibration enable, calibration output/error status, calibration value and delay, override/override-enable, calibration select, PSW values for links C-F, soft reset, status, and arbiter state.
- Lines 9705-9764 define low-power UNIPHY link controls for `UNIPHYLPA` and `UNIPHYLPB`: pixel-valid reset, minimum low-duration, per-channel inversion, lane stagger delay, HPD-gated link enable masks, channel crossbar sources, and overall link enable.
- Lines 9765-9826 expose DPCS interrupt controls. `DCIO_DPCS_TX_INTERRUPT` has repeated type/mask/occur triplets for TXA through TXG plus low-power TXLPA/TXLPB. `DCIO_DPCS_RX_INTERRUPT` exposes the same triplet for RXA.
- Lines 9827-9866 define eight identical `DCIO_SEMAPHORE0` through `DCIO_SEMAPHORE7` registers, each split into a 16-bit request field and a 16-bit grant field.
- Lines 9867-10560 define the main DC GPIO register model. Families generally appear as `_MASK`, `_A`, `_EN`, and `_Y` registers, where `_MASK` carries pad mask/pull/receive/strength controls, `_A` carries assigned or asserted value bits, `_EN` carries output-enable bits, and `_Y` carries observed/output value bits. Covered pads include generic GPIO A-G, DVO data/control/clock, DDC1-DDC6, DDCVGA, HSYNC/VSYNC, GENLK/swaplock, HPD1-HPD6, and panel power sequencing signals such as BLON, DIGON, and ENA_BL.
- Lines 10561-10653 define electrical control registers for AUX/I2C/DVO pads: `PHY_AUX_CNTL`, `DC_GPIO_I2CPAD_*`, `DC_GPIO_I2CPAD_STRENGTH`, `DVO_STRENGTH_CONTROL`, `DVO_VREF_CONTROL`, and `DVO_SKEW_ADJUST`.
- Lines 10654-10762 define I2S/SPDIF GPIO mask, value, enable, output, and drive-strength macros for I2S data/MCLK/BCLK/LRCK and SPDIF pins, including SPDIF1 analog/pull-up/RX/schmitt/input-mode controls.
- Lines 10763-11125 define broader pad enable/tuning controls: `DC_GPIO_TX12_EN`, `DC_GPIO_AUX_CTRL_0` through `_6`, `DC_GPIO_RXEN`, `AUXI2C_PAD_ALL_PWR_OK`, and `DC_GPIO_PULLUPEN`. These cover TX12 enables, fall slew selection, spike rejection, C/R selection, bias/res-bias, HPD tuning, AUX termination/swap/hysteresis, AUX per-port controls, DDC I2C-mode and 1.2 V enable bits, pad power-ok bits, pull-up enables, and AUX pad RX selection.
- Lines 11126-11161 define DAC macro controls: `BPHYC_DAC_MACRO_CNTL`, four `DAC_MACRO_CNTL_RESERVED*` registers, and `BPHYC_DAC_AUTO_CALIB_CONTROL`. Visible fields include DAC power/control, data enables, automatic calibration run/powerdown, comparator outputs, calibration masks, calibration selected output, resistance-power-down, and nominal calibration code.
- Lines 11162-11356 define `DISP_DSI_DUAL_CTRL` and 64 `DPHY_MACRO_CNTL_RESERVED0` through `DPHY_MACRO_CNTL_RESERVED63` registers. These are opaque full-width or reserved values rather than semantically named fields.
- Lines 11357-11665 define DisplayPort receiver AUX-channel registers. Covered areas include AUX reference pulse division, AUX control, HPD control, RX status and error masks, AUX DPHY TX/RX control/status, DMCU interrupt status/ack, CPU-to-DMCU and DMCU-to-CPU interrupts, AUX/EDID/DPCD/message/KSV buffer index/data registers, message timeout/buffer controls, scratch registers, and per-message pending flags.
- Lines 11666-12071 define DisplayPort receiver DPHY link state, DPCD-training mirrors, readiness/comma/status bits, per-lane error thresholds and counters, global BS/SR/CPBS error counters, lane setup/inversion, advanced LFSR correction options, seven-symbol-window detection, enable/clock control, ECF registers, enhanced-frame enable, forced MTP/header counts, dynamic deskew data/control, deskew bypass, internal reset controls, and the beginning of BS-interval-error-threshold-exceeded status.

## Control Flow

- There is no runtime control flow in this chunk. The C preprocessor emits constants that other C/C++ translation units use during compilation.
- The only ordering convention is structural: a comment names a hardware register, then all shift macros for that register appear before the corresponding mask macros. Consumers are expected to pair names, not rely on textual adjacency.
- Most register families use repetitive, lane/pad/port-indexed layouts. Examples include TX interrupt triplets, semaphores 0-7, DDC1-DDC6, HPD1-HPD6, AUX1-AUX6, DPHY lanes 0-3, and DPHY reserved registers 0-63.
- Runtime flows implied by the bits are outside this header: display driver code will perform read-modify-write sequences, poll status flags, clear/ack interrupts, run calibration/training, or configure pad electrical state using these macros.

## State And Invariants

- Every semantic bitfield is represented by at least one shift macro and usually a matching mask macro with the same register/field stem. A field value must be shifted by `__SHIFT` and constrained by `_MASK` before being merged into a register value.
- Masks are 32-bit constants with an `L` suffix. Several masks use the high bit, including `0x80000000L`; on platforms where `long` is 32-bit this can be signed as a C literal, so downstream code should treat these as bit masks rather than arithmetic values.
- The GPIO families encode a consistent state model across many pads: mask/pull/receive controls in `_MASK`, assigned values in `_A`, output enables in `_EN`, and resulting pin values in `_Y`. The exact electrical meaning of asserted bits is hardware-defined outside this chunk.
- DDC/AUX pads carry mode and electrical state beyond simple GPIO: AUX pad mode/polarity, hardware pull-down permission, clock/data drive strength, voltage-domain enables, termination, differential pair swap, hysteresis, and power-ok status.
- Interrupt/status/ack registers encode stateful hardware side effects. Names such as `*_OCCUR`, `*_ACK`, `*_CLEAR`, `*_STATUS`, and `*_PENDING` imply read/clear or write-to-ack behavior, but the header only defines positions and masks; side-effect semantics are in the register specification and driver usage.
- DPHY link state is per-lane and per-symbol in several places. Lanes 0-3 have repeated readiness, comma, error-threshold, error-count, lane setup, bypass, and reset fields. Correct code must preserve lane-to-bit mapping.
- The DPHY macro reserved register block exposes only full 32-bit `DPHY_MACRO_CNTL_RESERVED*_MASK` fields. Because the fields are semantically reserved/opaque, callers should not infer individual bit meaning from this chunk.
- The line range terminates before the mask macros for `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS`, so that register's visible definition is incomplete in this chunk.

## Dependencies

- This file is paired with DCE 12.0 register-offset headers and with AMDGPU/DC register access macros, normally helpers that take a register name plus `*_MASK` and `*_SHIFT` constants to perform packed bitfield operations.
- Correct interpretation depends on the DCE 12.0 ASIC register specification. The macro names expose field intent but not legal values, reset defaults, side effects, sequencing rules, timing requirements, or whether fields are read-only/write-only/write-one-to-clear.
- The GPIO/AUX/DDC/HPD macros are likely consumed by AMD display GPIO, I2C-over-AUX/DDC, HPD, panel-power, and connector-detection code outside this header.
- The UNIPHY and DPCS macros are dependencies for display-link bring-up, transmitter calibration, low-power link control, and interrupt handling code outside this chunk.
- The DPRX AUX/DPHY macros are dependencies for DisplayPort receiver-side support, DPCD/EDID/message buffer handling, link training, error counting, dynamic deskew, and DMCU interrupt coordination outside this header.
- Macro stability depends on generated naming conventions in neighboring chunks of this same file. Adjacent chunks define preceding/following registers in the same DCE 12.0 namespace.

## Risks

- This is a high-blast-radius generated hardware header: a wrong bit position or mask can silently misprogram display hardware, causing link-training failures, HPD/DDC/AUX breakage, panel power sequencing errors, interrupt storms, or unreadable status.
- The repeated register families are easy to copy/paste incorrectly. DDC1-DDC6, AUX1-AUX6, HPD1-HPD6, DPHY lanes 0-3, and semaphores 0-7 all rely on consistent indexing and bit spacing.
- Several field names contain `MASK_MASK` because the field itself is named `MASK`. This is intentional in the generated naming scheme, but it is visually confusing and can lead to mistaken grep-based edits.
- Hardware side effects are not represented. Fields named `ACK`, `CLEAR`, `RESET`, `RUN`, `PD`, `PWR_OK`, `OCCUR`, or `PENDING` require caller knowledge about write polarity, read-clear behavior, and sequencing.
- Full-width `0xFFFFFFFFL` masks for reserved or data registers make it possible for callers to overwrite all bits. For reserved macro-control registers, this should only be done by code that has external ASIC-specific knowledge.
- The visible chunk begins after earlier UNIPHY calibration definitions and ends before the `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS` register is complete, so isolated validation of family completeness is not possible from this range alone.
- Literal signedness and width can be subtle for high-bit masks with the `L` suffix. Existing kernel bitfield helpers usually handle this pattern, but ad hoc arithmetic or comparisons could be fragile.

## Unresolved Cross-Chunk References

- The preceding chunk likely contains earlier UNIPHY impedance-calibration definitions for links A-D and the start of the DCIO/UNIPHY calibration family; this chunk starts at `UNIPHY_IMPCAL_PSW_CD`.
- The following chunk is required to complete `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS`, including at least its mask definitions and any remaining fields after line 12071.
- Register address definitions for these names are outside this file or in a paired `dce_12_0_offset.h`-style header; this chunk only supplies bitfield packing constants.
- Driver code that actually uses these macros is outside this generated header, so legal values, programming order, polling loops, interrupt acknowledgement rules, and reset/calibration sequences cannot be confirmed here.
- The ASIC generation source for this header is not present in the chunk. If discrepancies are suspected, the authoritative register database or generated-header pipeline must be checked elsewhere.
