# Chunk Research: chunk_eab5d108c934_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 95605-98000

## Scope

This chunk is a middle slice of the generated DCN 3.2.0 shift/mask header. It contains C preprocessor constants for bitfield positions and masks in C20 PHY CR1 lane 1 digital TX/RX registers. The range is data-only: no functions, structs, enums, executable statements, or include-guard boundaries appear in this slice.

The chunk starts inside the `C20_PHY_CR1_LANE1_DIG_ASIC_TX_ASIC_OUT` register definition, beginning at the `RESERVED_15_4` shift and then the masks for that register. It proceeds through TX override, TX power-control, TX DCC/stat/clock-align/LBERT/FIFO, analog TX override/status/control registers, ASIC RX override/input/output registers, RX power-control, RX VCO calibration, RX CDR/DPLL/adaptation/stat/IQC registers, and analog RX override/calibration/control registers. It ends inside `C20_PHY_CR1_LANE1_DIG_ANA_XF_RX_ANA_IQC_DATA_ADJUST_CLK`, after the `VAL_MASK`; the remaining masks for that register are outside this requested range.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `C20_PHY_CR1_LANE1_DIG_<REGISTER>__<FIELD>__SHIFT` and `C20_PHY_CR1_LANE1_DIG_<REGISTER>__<FIELD>_MASK`.
- This line range contains 2,167 `#define` directives across 230 visible register names: 1,083 `__SHIFT` definitions and 1,084 `_MASK` definitions. The one-count imbalance is caused by the chunk starting after several shifts for the first visible register.
- Shift constants encode field least-significant-bit positions, usually in 16-bit PHY register layouts. Mask constants encode the field bit mask, using `L`-suffixed hexadecimal literals such as `0x0001L`, `0x00FFL`, `0xFFFCL`, and `0x8000L`.
- Register comment headers, for example `//C20_PHY_CR1_LANE1_DIG_TX_PWRCTL_TX_PSTATE_P0`, group the field constants. The comments are not consumed by the compiler but are useful generated structure for humans and validators.
- Major TX-side families include `DIG_ASIC_TX_OVRD_MISC`, `DIG_TX_PWRCTL_TX_PSTATE_*`, TX power-up timing, `DIG_TX_PWRCTL_TX_CTL/STATUS`, `DIG_TX_DCC_CTL_*`, `DIG_TX_STAT_*`, `DIG_TX_CLK_ALIGN_*`, `DIG_TX_LBERT_*`, `DIG_TX_FIFO_CTL`, and many `DIG_ANA_XF_TX_*` analog override/status/control registers.
- Major RX-side families include `DIG_ASIC_RX_OVRD_*`, `DIG_ASIC_RX_ASIC_IN/OUT_*`, `DIG_RX_PWRCTL_*`, `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, `DIG_RX_DPLL_*`, `DIG_RX_ADPTCTL_*`, `DIG_RX_STAT_*`, `DIG_RX_IQC_CTL_*`, and many `DIG_ANA_XF_RX_*` analog override/calibration/control registers.
- Fields include PHY lane handshake and request/status bits, power-state enables for analog/digital clocks and data paths, reset and calibration timing, DCC calibration controls, loopback/BERT controls, TX equalization and cursor overrides, RX adaptation controls and status, VCO/CDR tuning, DFE/CTLE/VGA/ATT status, slicer and DAC controls, IQ correction controls, and reserved bit ranges.

## Control Flow

There is no runtime control flow in this chunk. These macros affect execution only when included by DCN 3.2.0 driver code and used in register programming helpers.

Typical consuming flow:

1. A DCN 3.2 source file includes `dcn_3_2_0_offset.h` and this matching `dcn_3_2_0_sh_mask.h`.
2. Register-list macros or hand-written register access code select an offset macro from the offset header and one or more field macros from this header.
3. Helper macros combine a field value with `__SHIFT` and `_MASK` constants to form a masked MMIO update, or extract a field from a hardware register read.
4. The resulting write/read influences C20 PHY CR1 lane 1 TX/RX behavior during link bring-up, power transitions, calibration, diagnostics, or status collection.

The chunk therefore influences driver behavior indirectly. Incorrect shift/mask values can make otherwise valid MMIO accesses modify the wrong bits inside a PHY register.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes by itself.
- Constants in this slice define the bit layout for PHY register state in one C20 PHY CR1 lane: lane 1.
- Hardware state controlled by consumers includes TX/RX pstate sequencing, clock/data/reset enables, analog reference and serializer controls, RX detection and VBoost allowances, DCC calibration, TX equalization/cursor settings, RX CDR/VCO tuning, adaptation state machines, DFE/CTLE/VGA/ATT control/status, slicer/DAC controls, loopback/BERT facilities, IQ correction, and status counters.
- Reserved-field masks are explicitly represented. Consumers should normally avoid writing arbitrary non-reset values into reserved bit ranges unless a generated sequence or hardware workaround requires it.
- Many fields are override/value pairs, for example `*_OVRD_VAL` plus `*_OVRD_EN`, or hardware value plus override-enable. Correct programming generally requires setting the value field and enable field coherently.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`; it supplies register addresses, while this chunk supplies bit positions and masks.
- DCN 3.2 users visible in the tree include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`.
- PHY/link-specific consumers may also use related DPCS/DCIO generated headers. The register names in this slice correspond to C20 PHY CR1 lane 1 fields and are meaningful only when paired with the correct C20 PHY register offsets and access path.
- Register update helpers outside this chunk are responsible for applying masks and shifts correctly. This header does not provide typed accessors or validation of field widths.
- The authoritative source is likely AMD's generated register database. The generator is not present in this chunk, so semantic meaning beyond field names must be inferred from naming and surrounding generated structure.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit error in a `__SHIFT` or `_MASK` macro can silently write the wrong PHY control bit while compilation still succeeds.
- Shift and mask definitions must remain paired for each field. This requested range has expected boundary splits: the first visible register started before line 95605, and the final visible register continues after line 98000.
- Mask width must match the declared shift and field width. Validators should check masks relative to shifts, but must account for reserved fields and the chunk boundary at `C20_PHY_CR1_LANE1_DIG_ANA_XF_RX_ANA_IQC_DATA_ADJUST_CLK`.
- Token-pasting consumers depend on exact macro spelling, including the `C20_PHY_CR1_LANE1` instance path, register name, field name, and `__SHIFT` or `_MASK` suffix.
- Lane and PHY instance naming is part of the hardware contract. Accidentally copying these lane 1 CR1 fields into another lane, CR instance, or PHY generation could compile while programming the wrong hardware block.
- Override-enable fields are risky when set without the matching override value field. This is especially visible in analog TX/RX override, CDR/VCO, AFE, slicer, DCC, and IQC groups.
- Reserved masks cover significant portions of many 16-bit registers. Code that writes whole-register literals using these masks needs hardware documentation or generated defaults to avoid reserved-bit side effects.
- This is a generated header. Manual edits are high risk unless tied to an explicit hardware register-map correction.

## Unresolved Cross-Chunk References

- Lines immediately before 95605 contain the opening fields for `C20_PHY_CR1_LANE1_DIG_ASIC_TX_ASIC_OUT`, including `TX_ACK`, `DETRX_RESULT`, and `CALIB_STS` shifts.
- Lines after 98000 contain the remaining masks for `C20_PHY_CR1_LANE1_DIG_ANA_XF_RX_ANA_IQC_DATA_ADJUST_CLK` and then subsequent analog RX control registers such as calibration DAC enable, loopback control, AFE update enable, and sample-selection fields.
- Register offsets for every field in this chunk are outside this chunk in `dcn_3_2_0_offset.h` or related PHY/DPCS offset headers.
- Runtime sequencing for C20 PHY programming is outside this generated header. The chunk does not show which fields are initialized, polled, or modified together.
- Field semantics such as legal values, reset defaults, timing units, and override side effects are not documented here; they require the generated register database or hardware programming guide.
