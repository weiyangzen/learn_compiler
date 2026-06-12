# Chunk Research: chunk_45ef9798676e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 1-2534

## Scope

This chunk is the opening slice of the DCN 1.0 register shift/mask header. It contains the AMD copyright/license block, opens the `_dcn_1_0_SH_MASK_HEADER` include guard, and then defines generated preprocessor constants for hardware register fields.

The content is data-like C preprocessor API, not executable logic. Each hardware register field is represented by paired macros:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit position.
- `<REGISTER>__<FIELD>_MASK`, giving the already-positioned bit mask.

The requested range contains 2,061 `#define` lines. It starts at the top of the header and ends exactly at the last `DCCG_VSYNC_CNT_INT_CTRL` mask definition; the next register group, `DCCG_TEST_CLK_SEL`, begins at line 2535 outside this chunk.

## APIs And Data Defined

The chunk exposes macro constants for these visible hardware blocks:

- `dce_dc_hda_azcontroller_azdec`: HDA/AZ controller capability, version, payload, global control/status, wake/status, interrupt control/status, wall-clock, stream synchronization, CORB/RIRB DMA rings, immediate command/response interfaces, and DMA position buffer fields. The first pass uses `AZCONTROLLER0_` register-name prefixes.
- `dce_dc_hda_azendpoint_azdec`, `dce_dc_hda_azinputendpoint_azdec`, and `dce_dc_hda_azroot_azdec`: endpoint/root immediate command interface data/index fields, first with `AZENDPOINT0_`, `AZINPUTENDPOINT0_`, and `AZROOT0_` prefixes.
- `dce_dc_hda_azstream0_azdec` through `dce_dc_hda_azstream7_azdec`: output stream descriptor fields for streams 0 through 7. Each stream has the same descriptor register shape: control/status bits, link position, cyclic buffer length, last valid index, FIFO size, stream format, BDL lower/upper base address, and link-position alias. The first set uses `AZSTREAM<n>_0_` register-name prefixes.
- `dce_dc_mmhubbub_vga_dispdec[72..76]` and `[948..986]`: legacy VGA page-address and indexed VGA register fields such as CRTC, attribute controller, general status/control, sequencer, DAC, and graphics controller accessors.
- A second HDA/AZ controller/endpoint/root/stream set: mostly unprefixed controller/root/endpoint registers plus `AZSTREAM<n>_1_` stream descriptor fields. This mirrors the earlier HDA fields and appears to describe another generated register-name namespace or instance.
- `dce_dc_mmhubbub_vga_dispdec`: main VGA control/status fields, including render control, sequencer reset control, mode control, surface/base address, HDP/cache control, per-display `D1VGA_CONTROL` through `D6VGA_CONTROL`, interrupt/status/clear registers, QoS, source select, and related timing/status controls.
- `dce_dc_dccg_dccg_dispdec`: display clock generator fields for PHY PLL pixel-clock resync, DP DTO enable/phase/modulo, clock-gating turn-on/off delays, REF/MIPI/SYM/DISP/SOC/DPP clocks, DCCG deep-sleep and GTC DTOs, AV sync counters, millisecond/microsecond time bases, DISPCLK frequency ramping, performance monitor controls, gate-disable controls, OTG pixel-rate controls 0 through 5, soft resets, DVO clock skew controls, audio DTO source/phase/module registers, VSYNC latch values for OTG0 through OTG5, and `DCCG_VSYNC_CNT_CTRL` / `DCCG_VSYNC_CNT_INT_CTRL`.

There are no C types, functions, enums, static variables, or inline helpers in this chunk. The macros are the API surface consumed by AMD display code through register access helper macros that paste register and field names into concrete `_SHIFT` and `_MASK` identifiers.

## Control Flow

There is no runtime control flow in the chunk. The only preprocessor flow is the include guard opened at the top:

- `#ifndef _dcn_1_0_SH_MASK_HEADER`
- `#define _dcn_1_0_SH_MASK_HEADER`

Consumer control flow exists outside this file. Driver code includes this header alongside register offset headers, then uses generated field names in read/modify/write paths, interrupt setup paths, clock programming, HDA/audio setup, VGA programming, and DCCG timing/clock configuration. In those call sites, these macros determine how values are shifted into MMIO registers and how fields are masked out after register reads.

## State And Data Effects

The chunk itself has no storage and mutates no state. Its effects are compile-time substitutions that influence later register access:

- Write paths depend on `_SHIFT` and `_MASK` values to place field values in the intended bit lanes.
- Read paths depend on masks and shifts to extract hardware state such as interrupt status, FIFO readiness, VGA status, clock enable state, DTO counters, and VSYNC latch interrupts.
- Control/status fields with the same bit for status and clear are represented independently, for example `DCCG_VSYNC_CNT_INT_CTRL__DCCG_VSYNC_CNT_OTG<n>_LATCH_INTERRUPT__SHIFT` and `..._CLEAR__SHIFT` share the same positions. That reflects hardware semantics where writing a bit may clear a latched status.
- Many DCCG and VGA fields directly affect display clocks, resets, gating, timing sources, and interrupt delivery when used by consumer code.

## Dependencies

This header depends on C preprocessor inclusion only. It has no include directives in this chunk and does not depend on local types.

External dependencies are generated-name conventions and companion headers:

- Register offset/address headers for DCN 1.0 provide the corresponding register addresses. This file provides only field positions and masks.
- AMD display register helper macros such as local `FN(reg_name, field_name)` patterns, `REG_SET`, `REG_UPDATE`, `REG_GET`, and related table initializers depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming scheme.
- The chunk is included by DCN 1.0 display components such as IRQ service, GPIO translation/factory code, and DC resource setup. Other ASIC generations have similarly named `_sh_mask.h` headers with overlapping fields, so per-generation include selection matters.
- Hardware documentation or the generator that produced the header is an implicit dependency for validating field positions.

## Risks And Invariants

- This is generated hardware ABI data. A one-bit change can silently redirect writes to reserved or unrelated hardware fields, break status polling, or corrupt clock/reset programming.
- The shift and mask for each field must stay consistent: `((value << SHIFT) & MASK)` is the expected consumer model. If a mask is not aligned with its shift, helper macros can produce truncated or misplaced field values.
- Repeated stream and OTG blocks must remain instance-consistent. The visible `AZSTREAM0..7` and `OTG0..5` groups intentionally duplicate field layouts with only the instance number changed.
- Some register namespaces are duplicated, first with `AZCONTROLLER0_`/`AZSTREAM<n>_0_` prefixes and later with unprefixed or `AZSTREAM<n>_1_` names. Consumers may depend on the distinction between these generated aliases; collapsing or deduplicating them would be risky.
- Mask literals use an `L` suffix and include full-width values such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L`. Porting or formatting tools must preserve the intended unsigned bit pattern despite the signedness of `long` varying by architecture.
- Interrupt clear/status aliases that share a bit position are intentional. Automated duplicate-detection should not remove one name just because the numeric shift/mask matches another field.
- The include guard is opened here but closed outside this range; this chunk alone is not a complete header.

## Unresolved Cross-Chunk References

- The include guard closing `#endif` is outside this chunk.
- The immediately following `DCCG_TEST_CLK_SEL` register field group begins at line 2535 and is outside the requested range.
- The `dce_dc_dccg_dccg_dfs_dispdec` block, including `DENTIST_DISPCLK_CNTL`, starts after this range and is needed for the rest of DCCG/DFS clock programming coverage.
- Companion DCN 1.0 register address headers are outside this chunk; without them this range cannot map fields to MMIO offsets.
- Consumer register tables and helper macros that paste these names into field descriptors are outside this chunk.
- The generator or hardware source of truth for these field definitions is not visible here, so this chunk cannot independently verify that the masks match the ASIC specification.
