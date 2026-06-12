# Chunk Research: chunk_b915c823bc93_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 39706-42229

## Scope

This chunk is a generated DCN 3.2.1 register shift/mask header slice. It begins inside the `DIO_LINKB_CNTL` field list, covers DCIO display decode, GPIO/DDC/HPD/AUX pad control, UNIPHY reserved macro-control windows, panel power sequencing and backlight PWM registers, and ends inside the `DSCC0_DSCC_PPS_CONFIG20` Display Stream Compression PPS range-table register.

The content is data-only C preprocessor material. It defines no functions, structs, enums, or executable statements. The visible API is 2,086 `#define` constants: 1,043 `__SHIFT` macros and 1,043 `_MASK` macros. The total shift/mask count is balanced in this line range, but the first and last register groups are split across chunk boundaries.

## APIs And Data Defined

- The exported surface is the standard AMD register field convention: `<REGISTER>__<FIELD>__SHIFT` gives the bit position and `<REGISTER>__<FIELD>_MASK` gives the corresponding 32-bit register mask.
- Values are hexadecimal integer constants, mostly with `L` suffixes, intended for token-pasted register helper macros in AMD display code.
- This file is a field-layout companion to the matching DCN 3.2.1 register offset header. Offsets and base addresses are not present in this chunk.

Major visible register groups:

- DIO link and generic DCIO controls: continuation of `DIO_LINKB_CNTL`, complete `DIO_LINKC_CNTL` through `DIO_LINKF_CNTL`, `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, UNIPHY A-E link inversion and channel crossbar source fields, `DCIO_WRCMD_DELAY`, `DC_PINSTRAPS`, and `DCIO_SPARE` at lines 39706-39881.
- DCIO status/control registers: `INTERCEPT_STATE`, pattern generator value/enable, backlight PWM frame-start display select, genlock/swaplock GSL pad control, and `DCIO_SOFT_RESET` bits for UNIPHY A-G, DSYNC A-G, and PWRSEQ0/1 at lines 39882-39963.
- Chip-level GPIO registers: generic GPIO mask/A/en/Y fields, DDC1-DDC5 and DDCVGA mask/A/en/Y fields, genlock and swaplock GPIO fields, HPD mask/A/en/Y fields, drive strength, pull-up, receive enable, TX impedance, TX12 enable, AUX/HPD analog pad controls, and AUX/I2C pad power-good status at lines 39965-40906.
- UNIPHY reserved windows: `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, repeated for UNIPHY1, UNIPHY2, UNIPHY3, and UNIPHY4 at lines 40909-41789. Each reserved register exports a full 32-bit `UNIPHY_MACRO_CNTL_RESERVED` field.
- Panel power sequence and PWM block: `DC_GPIO_PWRSEQ_EN`, `DC_GPIO_PWRSEQ_CTRL`, `DC_GPIO_PWRSEQ_MASK`, `DC_GPIO_PWRSEQ_A_Y`, `PANEL_PWRSEQ_CNTL`, `PANEL_PWRSEQ_STATE`, delay/ref-div registers, `BL_PWM_CNTL`, `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, `BL_PWM_GRP1_REG_LOCK`, and `PWRSEQ_SPARE` at lines 41794-41967.
- DSC compressor 0 DSCC block: `DSCC0_DSCC_CONFIG0`, `DSCC0_DSCC_CONFIG1`, `DSCC0_DSCC_STATUS`, `DSCC0_DSCC_INTERRUPT_CONTROL_STATUS`, and `DSCC0_DSCC_PPS_CONFIG0` through the visible part of `DSCC0_DSCC_PPS_CONFIG20` at lines 41970-42229.

## Control Flow

There is no direct runtime control flow in this chunk. The constants influence control flow indirectly through register access helpers that include this header and write or read hardware fields.

Typical consuming flow:

1. DCN 3.2.1 display code binds a register symbol from the offset header to field shift/mask symbols from this header.
2. Register helper macros clear a `_MASK`, shift a value by `__SHIFT`, and write the result through MMIO.
3. Hardware state changes in the DCIO, GPIO/DDC/HPD/AUX, UNIPHY, PWRSEQ/PWM, or DSC DSCC block.
4. Driver control flow may later poll or branch on decoded status bits such as HPD receive state, power sequence done/state fields, PWM update pending, DSCC double-buffer update pending, or DSCC overflow/underflow/end-of-frame interrupt status.

The DSCC interrupt control/status group is especially control-flow relevant: it packs occurrence bits and interrupt-enable bits for four rate buffers, four rate-control buffer models, and end-of-frame-not-reached handling into one register at lines 41988-42040.

## State And Data Effects

- This chunk has no mutable software state. Its constants are compile-time data.
- Runtime writes using these masks can configure display link encoder selection, generic output clocks, UNIPHY lane inversion/crossbar routing, DCIO soft resets, GPIO ownership and output enables, DDC/AUX pad mode and polarity, HPD input conditioning, panel power sequencing, backlight PWM timing, and DSC PPS/rate-control parameters.
- Runtime reads using these masks can observe pinstrap configuration, intercept state for PWRSEQ/DPCS blocks, GPIO input/readback values, HPD receive status, AUX/I2C pad power-good state, panel power sequence state/done, PWM frame-start/update-pending status, DSCC update-pending status, and DSCC error/interrupt occurrence bits.
- Several register groups include fields whose names imply write-side side effects or latched status handling, such as soft reset fields, power sequence target/override bits, PWM register lock/update controls, and DSCC interrupt-control/status bits. This header does not encode read/write/clear semantics; it only provides positions and masks.
- The UNIPHY reserved windows expose full 32-bit fields. Consumers can write arbitrary bit patterns if they use these macros, so correctness depends entirely on external hardware documentation or generated register programming tables.

## Dependencies

- Direct dependency is the C preprocessor: consumers include this header and use the macros during compilation.
- The practical companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`, which supplies register addresses for the field names defined here.
- AMD display register helpers depend on exact macro spelling and separators: register prefix, double-underscore field separator, `__SHIFT`, and `_MASK`.
- The chunk belongs to the DCN 3.2.1 ASIC register family. Similar generated headers for neighboring DCN versions may have near-identical layouts, but this file is the version-specific ABI for DCN 3.2.1 driver code.
- Hardware meaning depends on AMD DCIO, GPIO, UNIPHY, power-sequencer, PWM, and DSC register specifications, none of which are embedded in this header.

## Risks And Invariants

- Generated-map fidelity is the main invariant. A single incorrect shift or mask can compile cleanly while programming the wrong hardware bits.
- Boundary groups are incomplete in this chunk: `DIO_LINKB_CNTL` starts before line 39706, and `DSCC0_DSCC_PPS_CONFIG20` continues after line 42229. Any local per-register validation must account for those boundaries.
- Repeated DDC, AUX, HPD, and UNIPHY patterns are copy-sensitive. Instance prefix mistakes such as applying a DDC3 mask in a DDC4 table would be hard to catch at compile time.
- Some fields use non-uniform packing. HPD A/Y fields place HPD5 and HPD6 at bits 26 and 28, while HPD mask/enable groups have different spacing; consumers should not infer all instance layouts from one group.
- Several `_MASK_MASK` macro names are intentional because the hardware field itself is named `*_MASK`. String-based tooling must avoid treating this as a duplicate suffix error.
- Full-register masks such as `DCIO_SPARE__DCIO_SPARE_MASK`, `PWRSEQ_SPARE__PWRSEQ_SPARE_MASK`, and all `UNIPHY_MACRO_CNTL_RESERVED_MASK` values are broad `0xFFFFFFFFL` masks. Accidental writes through these fields can affect reserved or implementation-defined hardware state.
- Power sequencing and backlight PWM fields affect panel enable timing and brightness. Incorrect delay, ref-div, lock, or override programming can produce visible display failures or unsafe panel sequencing.
- DSCC PPS fields encode DSC protocol parameters. Incorrect bit widths, range QP fields, chunk size, picture/slice dimensions, or rate-control thresholds can corrupt compressed display streams.

## Unresolved Cross-Chunk References

- Lines before 39706 contain the beginning of `DIO_LINKB_CNTL`, including `ENC_TYPE_SEL__SHIFT` and `HPO_HDMI_ENC_SEL__SHIFT` at lines 39704-39705. This chunk only contains its `HPO_DP_ENC_SEL__SHIFT` and masks.
- Lines after 42229 contain the rest of `DSCC0_DSCC_PPS_CONFIG20`, specifically `RANGE_MAX_QP10_MASK` and `RANGE_BPG_OFFSET10_MASK`, followed by later PPS config registers.
- The address offsets, register base selection, and any generated register tables that pair these masks with offsets are outside this chunk.
- Legal field values, reset defaults, side-effect rules, and read/write/clear behavior are not defined here and must be resolved from hardware documentation or consuming AMD display code.
- The header continues well beyond this chunk, so whole-file conclusions about all DCN 3.2.1 register domains require adjacent chunk reports and the final merged per-file report.
