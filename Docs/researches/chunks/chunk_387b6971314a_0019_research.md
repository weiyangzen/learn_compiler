# Chunk Research: chunk_387b6971314a_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 44551-47061

## Scope

This chunk is a generated-style AMD DCN 3.1.2 register field header slice. It contains preprocessor constants for register bit shifts and masks only. There are no C functions, structs, enums, variables, conditionals, or executable statements in this range.

The slice starts in the tail of `UNIPHYC_CHANNEL_XBAR_CNTL` definitions and ends in the middle of `DC_PERFMON19_PERFCOUNTER_STATE`. Complete visible areas include DCIO link/GPIO definitions, large repeated UNIPHY reserved-register blocks, two panel power sequencer instances, DSC compressor and DSC interface fields, DSC top control/debug fields, and the beginning of DC perfmon counter 19 fields.

## APIs And Data Defined

The exposed API is a set of `#define` names consumed by AMD display register helper code. Each hardware field generally has a `...__FIELD__SHIFT` constant and a matching `...__FIELD_MASK` constant. Masks are 32-bit register bit patterns with `L` suffixes; full-register reserved/status fields use `0xFFFFFFFFL`.

Major register families visible in this chunk:

- Tail of DCIO UNIPHY link routing: `UNIPHYC_CHANNEL_XBAR_CNTL`, complete `UNIPHYD_LINK_CNTL`, `UNIPHYD_CHANNEL_XBAR_CNTL`, `UNIPHYE_LINK_CNTL`, and `UNIPHYE_CHANNEL_XBAR_CNTL` fields for channel inversion, power-sequencer selection, and lane crossbar sources.
- DCIO chip-level controls: `DCIO_WRCMD_DELAY`, `DC_PINSTRAPS`, `INTERCEPT_STATE`, `DCIO_BL_PWM_FRAME_START_DISP_SEL`, genlock/swaplock pad controls, and `DCIO_SOFT_RESET` bits for UNIPHY, DSYNC, and PWRSEQ reset lines.
- GPIO register fields in address block `dce_dc_dcio_dcio_chip_dispdec`: generic GPIO A-G masks/data/enables, DDC1-DDC5 and DDCVGA mask/data/enable/readback fields, genlock and swaplock GPIO fields, HPD1-HPD6 fields, PWRSEQ GPIO enables, pad strength controls, AUX pad controls, AUX/I2C/HPD slew/spiker/comparator/bias controls, RX enable and pull-up enable groups, and `AUXI2C_PAD_ALL_PWR_OK`.
- UNIPHY macro reserved banks: `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `...57`, similarly complete `UNIPHY2`, `UNIPHY3`, and `UNIPHY4` reserved banks, each defining a full-width `UNIPHY_MACRO_CNTL_RESERVED` field.
- Panel power sequencers: complete `PWRSEQ0_*` and `PWRSEQ1_*` field sets for GPIO enable/control/mask/A/Y, panel power sequence control/state/delays/reference dividers, backlight PWM control, PWM period, group register locking, and spare full-register fields.
- DSC compressor core in `dce_dc_dsc0_dispdec_dscc_dispdec`: `DSCC0_DSCC_CONFIG0/1`, status, interrupt control/status, PPS configuration registers `0` through `22`, memory power control, squared-error accumulators, max absolute error registers, rate-buffer fullness registers, rate-control-buffer fullness registers, and debug bus rotation.
- DSC input interface and top registers: `DSCCIF0_DSCCIF_CONFIG0/1`, `DSC_TOP0_DSC_TOP_CONTROL`, and duplicated `DSC_TOP0_DSC_DEBUG_CONTROL` definitions.
- Perfmon start: `DC_PERFMON19_PERFCOUNTER_CNTL`, `DC_PERFMON19_PERFCOUNTER_CNTL2`, and the beginning of `DC_PERFMON19_PERFCOUNTER_STATE`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time effect is macro substitution when another source file includes this header.

The implied external flow is register access code selecting a register address from a companion address header, then using these `_MASK` and `_SHIFT` constants to compose writes, extract readback fields, poll status bits, or enable interrupts. Examples implied by field names include setting lane crossbar sources, toggling soft reset bits, configuring GPIO/HPD/DDC/AUX pads, sequencing panel power and backlight PWM, programming DSC PPS values, checking DSC buffer underflow/overflow state, and configuring perf counters.

## State And Data Effects

The header itself owns no storage and mutates no state. It describes fields in mutable display hardware registers:

- DCIO transport and pad state: UNIPHY channel routing/inversion, DSYNC/UNIPHY/PWRSEQ reset bits, pinstrap readback, intercept state, DDC/HPD/AUX/genlock/swaplock GPIO configuration, pad strength, receiver enable, pull-up enable, and pad power-good status.
- Panel state: PWRSEQ GPIO routing for `VARY_BL`, `DIGON`, and `BLON`; panel enable/target-state/sync/digon/blon control; state readback; power-up/down timing; PWM reference dividers; active PWM count, period, update locking, frame-start update behavior, and spare power sequencer register bits.
- DSC state: compressor slice count, rate-control model size, double-buffer update pending, overflow/underflow interrupt status and enables, PPS payload fields, DSC memory power state, error measurement readback, rate buffer fullness, and debug bus rotation.
- Perfmon state: performance counter event selection, increment/run/interrupt/restart controls, count value type, hardware stop selections, counter-off selection, and visible state selector fields for counters 0 through part of counter 1 at the chunk end.

Correctness of these constants directly affects MMIO field encoding and decoding in consumers. A wrong mask or shift may compile cleanly while programming the wrong hardware bit.

## Dependencies

This chunk depends on surrounding generated AMD DCN register infrastructure:

- Companion `dcn_3_1_2` register address headers provide register offsets or indices. This `_sh_mask` header only defines field positions.
- AMD display register helper macros/functions combine register addresses with these field masks and shifts for read-modify-write operations.
- Hardware naming and address-block comments tie these constants to DCIO, PWRSEQ, DSC, DSCCIF, DSC top, and DC perfmon blocks for DCN 3.1.2 ASICs.
- Consumers must use integer types appropriate for 32-bit register bit operations, especially for masks with bit 31 set or full-width `0xFFFFFFFFL`.

No local include directives, conditional compilation, or generated helper macros are visible inside the requested line range.

## Risks And Invariants

- The chunk boundaries split logical register groups. It starts after earlier `UNIPHYC_CHANNEL_XBAR_CNTL` shifts and ends before the rest of `DC_PERFMON19_PERFCOUNTER_STATE` masks.
- Repeated hardware schemas must remain aligned across instances. `PWRSEQ0_*` and `PWRSEQ1_*` are structurally identical in this range; UNIPHY reserved banks 1-4 repeat the same reserved full-register pattern; DDC1-DDC5 largely repeat mask/A/EN/Y layouts.
- Shift/mask pairs are the central invariant. For example, fields at shift `0x1f` use `0x80000000L`, 16-bit upper-half fields use `0xFFFF0000L`, and full-width reserved/error/spare fields use `0xFFFFFFFFL`.
- Many names differ only by endpoint/index number, such as `DC_GPIO_DDC3_*` versus `DC_GPIO_DDC4_*` or `DCIO_UNIPHY2_*` versus `DCIO_UNIPHY3_*`. Manual edits can silently target the wrong hardware field.
- The duplicated `DSC_TOP0_DSC_DEBUG_CONTROL` block appears verbatim twice in this slice. If generated intentionally it is harmless because the values match, but divergent duplicate definitions in future regeneration would create preprocessor redefinition risk.
- Reserved UNIPHY macro registers expose full-width writable-looking masks without semantic field names. Consumers need external hardware guidance before writing them.
- Signedness can matter in downstream code if `L`-suffixed high-bit masks are used in signed arithmetic instead of unsigned register operations.

## Unresolved Cross-Chunk References

- The beginning of the `UNIPHYC_CHANNEL_XBAR_CNTL` block appears before line 44551, so the full `UNIPHYC` definition set is outside this chunk.
- The chunk includes only `UNIPHYD` and `UNIPHYE` link/xbar groups here; neighboring chunks are needed to confirm all UNIPHY link instances and any `UNIPHYF/G` definitions.
- `dce_dc_dcio_dcio_uniphy0_dispdec` is named immediately before the `UNIPHY1` block, but no `UNIPHY0` reserved fields are visible in this range.
- The complete `DC_PERFMON19_PERFCOUNTER_STATE` register continues after line 47061, including remaining masks and any later perfmon counter 19 registers.
- Actual register addresses, register access ordering, locking, polling timeouts, and hardware side effects are in companion headers and driver source outside this header slice.
- The DSC PPS fields in this chunk define bit layouts but not the algorithm that computes PPS values; that logic must be inspected in DSC programming code outside this chunk.
