# Chunk Research: chunk_87a483c1b597_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 21544-23904

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.2 shift/mask header. It defines C preprocessor constants for DPCS system, supervisor, lane digital, and lane analog register bitfields in the `DPCSSYS_CR0_*` namespace.

The range is data-only. It has no functions, structs, enums, executable statements, branches, or include-guard logic. It starts at the `DPCSSYS_CR0_SUPX_DIG_RTUNE_DEBUG` register marker and ends inside `DPCSSYS_CR0_LANEX_ANA_RX_ATB_MEAS1`, after the first mask line for `master_atb_en`.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `DPCSSYS_CR0_<block>__<field>__SHIFT` and `DPCSSYS_CR0_<block>__<field>_MASK`.
- This line range contains 2,140 `#define` lines across 221 visible register groups.
- Most register groups expose paired shift and mask constants for each field. Masks are 16-bit layouts stored as long integer literals, usually formatted as 32-bit hex with an `L` suffix, such as `0x00000001L` or `0x0000FF00L`.
- Many groups include `RESERVED_*`, `NC*`, or `RSVD_*` fields. These document the bit layout but are not evidence that driver code should write those bits.
- `DPCSSYS_CR0_SUPX_DIG_RTUNE_DEBUG` is visible with only shift constants in this chunk; there are no corresponding mask constants before the next register marker in this file slice.

Major visible register families:

- Supervisor RTUNE and analog control: `SUPX_DIG_RTUNE_*` calibration debug/config/status/set-value fields; `ANA_MPLLA_*` and `ANA_MPLLB_*` override fields for PLL clock enables, output enables, reset, calibration, feedback, gearshift, standby, charge-pump/integrator settings, and PMIX controls; analog RTUNE override and status fields; bandgap/reference fast-start and reset override fields.
- Lane digital ASIC override and ASIC input/output: `LANEX_DIG_ASIC_*` fields for lane loopback, TX/RX request, pstate, rate, width, data enable, low-power detect, inversion, reset, clock ready, detect RX request, beacon, async data, CDR/adaptation/termination controls, equalizer fields, ACK/status override fields, and cross-lane master/shift synchronization controls.
- TX digital power and calibration: `LANEX_DIG_TX_PWRCTL_*` pstate definitions for P0/P0S/P1/P2, TX analog clock/data/reset/serial enable state, RX detect allowance, VBOOST/DCC options, power-up timing, and DCC DAC address/data/control/range/select/ack fields.
- RX digital power, VCO, CDR, DPLL, adaptation, and statistics: `LANEX_DIG_RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_CDR_*`, `RX_DPLL_*`, `RX_ADPTCTL_*`, and `RX_STAT_*` register fields for RX analog enables, CDR/deserializer/VCO state, calibration timing/status, spread-spectrum counters/gains, DPLL bounds, adaptive CTLE/VGA/ATT/DFE settings, adaptation status, slicer levels, pattern matching, counters, sample control, and stop/control fields.
- MPHY and digital-to-analog override bridges: MPHY RX PWM/termination fields and `LANEX_DIG_ANA_*` controls that drive or override TX/RX analog knobs, including TX output and EQ controls, RX CTL/PWR/VCO/CAL/DAC/AFE/scope/slicer/term controls, status readbacks, signal detect overrides, TX DCC DAC overrides, and MPHY analog override fields.
- Lane analog TX/RX controls: `LANEX_ANA_TX_*` measurement, power override, ATB, DCC, termination, clock, miscellaneous, and reserved fields, followed by `LANEX_ANA_RX_*` clock/CDR/slicer/power/squelch/calibration and ATB measurement fields.

## Control Flow

There is no runtime control flow in this chunk. These macros affect execution only when included by AMD display/DPCS code that uses generated register helper macros to construct MMIO reads, writes, masks, and field updates.

The typical consuming flow is:

1. DCN 3.1.5 resource code includes `dpcs_4_2_2_offset.h` and this matching `dpcs_4_2_2_sh_mask.h`.
2. Register-list and mask/shift-list macros, such as the DPCS DCN31 link-encoder lists, paste register and field names into `__SHIFT` and `_MASK` symbols.
3. Driver register helpers combine an `ix...` offset from the offset header with the field mask and shift from this header.
4. Runtime code then programs or polls the hardware register state: TX/RX power states, resets, PLL enables, clock alignment, RX adaptation, DCC/RTUNE calibration, analog overrides, status counters, and debug/ATB measurements.

Any actual sequencing, timeout handling, IRQ behavior, polling, firmware handoff, or link-training decision logic lives outside this generated header.

## State And Data Effects

- This chunk has no mutable software state and performs no reads or writes.
- The constants describe hardware-visible state layout. Downstream consumers can use them to alter DPCS supervisor and lane state through MMIO.
- The state represented here includes RTUNE RX/TX calibration values, MPLLA/MPLLB and bandgap/reference enables, lane TX/RX request and pstate controls, TX/RX analog power sequencing, RX VCO/CDR/DPLL calibration state, RX adaptation and equalization values, RX statistics and pattern-match counters, MPHY low-speed/PWM controls, analog TX EQ/termination/DCC settings, analog RX slicer/squelch/power controls, and ATB measurement selection.
- Override fields are a recurring state convention. Many registers pair a value field with an `*_OVRD_EN`, `ovrd_*`, or `override_*` field. The value bitfield alone may be inert unless its paired override-enable bit is asserted by consumer code.
- Status/readback fields such as ACK, valid, calibration done, VCO status, adaptation status, error levels, counters, and measurement outputs are mixed with control fields in adjacent generated groups; consumers need the matching offset and register access semantics to know whether a field is writable, read-only, write-one-clear, or self-clearing.

## Dependencies

- The matching address/offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; this chunk defines field positions and masks only, not register addresses.
- Direct tree inclusion of this exact header was found in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, alongside the matching offset header.
- `dcn315_resource.c` feeds DPCS register offsets and masks into link encoder register tables through `DPCS_DCN31_REG_LIST(id)` and `DPCS_DCN31_MASK_SH_LIST(__SHIFT/_MASK)`.
- The DPCS list macros are declared in `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h`; this chunk's field definitions are a lower-level hardware map consumed indirectly by those generated tables and by AMD register helper macros.
- Nearby generation variants exist in the same directory, including DPCS 3.1.4, 4.2.0, and 4.2.3 shift/mask headers. Similar symbol names may have different masks, capitalization, reserved fields, or field availability across generations.

## Risks And Invariants

- Exact macro spelling is API-significant. Token-pasting register helpers rely on the generated names, suffixes, and field capitalization matching the offset tables and consuming macros.
- Shift/mask consistency is the core invariant. A field mask must cover the bit positions implied by its shift and width. Changing either side independently can corrupt adjacent fields in MMIO updates.
- Most fields appear to be 16-bit register layouts, even though masks are printed as 32-bit hex literals. Consumers must not infer a wider writable register just from the literal width.
- Reserved and not-connected masks should be treated as layout documentation, not as permission to write those bits.
- Override-enable patterns are operationally risky. Forcing stale or inconsistent override values for reset, request, PLL, clock, adaptation, DCC, RTUNE, TX/RX termination, or analog power controls can break lane bring-up or leave hardware/firmware handshakes inconsistent.
- TX and RX pstate groups repeat similar bit layouts across P0, P0S, P1, and P2. Manual edits to one pstate without corresponding generated changes to the others would create hard-to-debug power sequencing differences.
- Status, clear, enable, control, and data fields are adjacent in the generated file. Downstream code must rely on the hardware spec and access helpers, not the field name alone, to decide how to read or write a register safely.
- Cross-generation duplication is easy to confuse. This DPCS 4.2.2 file is included by DCN 3.1.5 resource code, while other DCN/DPCS generations carry similar `DPCSSYS_CR0_*` symbols with different formatting or field sets.

## Unresolved Cross-Chunk References

- The previous chunk ends with `DPCSSYS_CR0_SUPX_DIG_CLK_RST_REF_VPHUD`; that register is complete before this chunk, but its surrounding clock/reset supervisor context is outside this range.
- `DPCSSYS_CR0_SUPX_DIG_RTUNE_DEBUG` has only shift definitions visible here. If consumers require masks for those fields, their absence must be understood from the generator or surrounding hardware contract, not from this chunk alone.
- `DPCSSYS_CR0_LANEX_ANA_RX_ATB_MEAS1` continues after line 23904. The masks for `meas_atb_vp`, `meas_atb_gd`, `meas_atb_vreg_vco`, `meas_atb_vreg_clk`, `meas_atb_vreg_iqc`, `regs_fb_div_ctrl`, `rx_vreg_clk_bypass`, and `RESERVED_15_8` are in the next chunk.
- Register offsets for all fields are outside this file slice in `dpcs_4_2_2_offset.h`.
- The runtime users that decide sequencing, access type, polling, firmware coordination, and link-training behavior are outside this header chunk.
- The generator or authoritative hardware database that produced these constants is not visible in the requested range.
