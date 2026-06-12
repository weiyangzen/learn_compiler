# Chunk Research: chunk_bb4d8a3adf7d_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 26297-28647

## Scope

This chunk is a generated AMD DPCS 4.2.2 ASIC register shift/mask header segment. It contains C preprocessor constants only: each visible hardware register field is represented by a `__SHIFT` macro and a matching `_MASK` macro, grouped by register comment headers such as `//DPCSSYS_CR1_LANE1_DIG_RX_CDR_CDR_CTL_0`.

The range starts inside `DPCSSYS_CR1_SUP_DIG_ANA_MPLLB_OVRD_OUT_0`: the register comment and first four shift macros are just before the requested slice, while this chunk begins at `MPLLB_CLK_EN_OVRD_EN__SHIFT`. It ends inside `DPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CTL1`: later masks for `SC_PAUSE`, `STAT_CLK_EN`, `DATA_DLY_SEL`, `VLD_LOSS_CLR`, and `VLD_CTL` continue after line 28647.

Within the requested lines there are 2,143 `#define` lines, grouped under 208 visible register comment markers. The content covers the end of common CR1 support analog override fields, a broad lane 0 transmit/stat/analog register span, and the beginning-to-middle of lane 1 ASIC/TX/RX control, calibration, adaptation, and statistic fields.

## APIs And Data Defined

The chunk exposes preprocessor constants consumed by AMDGPU display/PHY register access code. It defines no functions, types, storage objects, inline helpers, or executable APIs.

The visible macro API convention is consistent:

- `DPCSSYS_CR1_...__FIELD__SHIFT` gives the bit offset for a field.
- `DPCSSYS_CR1_...__FIELD_MASK` gives the already shifted bit mask, usually with an `L` integer suffix.
- Register names are encoded in the macro prefix, while field names are encoded after the double underscore.

Major visible register families include:

- Common support analog controls: `SUP_DIG_ANA_MPLLB_OVRD_OUT_*`, `RTUNE_OVRD_OUT`, `ANA_STAT`, `BG_OVRD_OUT`, and MPLLA/MPLLB PMIX override fields. These describe MPLL B clocks, reset/calibration, charge-pump/current fields, RTUNE, bandgap/reference regulator, and analog status bits.
- Lane 0 digital ASIC interface: lane loopback/enable fields, TX override input banks 0-5, TX override outputs, RX override output, lane ASIC inputs, TX ASIC input/output reflections, and RX ASIC output reflections.
- Lane 0 TX power/control and diagnostics: TX power states `P0`, `P0S`, `P1`, `P2`, power-up timing registers, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT controls.
- Lane 0 RX statistic blocks: load values, data masks, pattern match controls, statistic controls, sample counters, statistic counters 0-6, compare clock control, additional match controls, and statistic stop controls.
- Lane 0 analog TX blocks: digital analog TX override outputs, termination-code overrides, TX equalization overrides, analog status, DCC DAC overrides, TX power/measurement/alternate test bus fields, DCC control, term-code controls, override clock, and miscellaneous/reserved analog TX registers.
- Lane 1 digital ASIC interface: matching lane/TX override and ASIC reflection groups plus RX override input groups, RX equalization override groups, RX CDR/VCO ASIC inputs, OCLA fields, and TX override outputs.
- Lane 1 TX power/control diagnostics: the same TX power state, timing, DCC DAC, clock alignment, and TX LBERT families visible for lane 0.
- Lane 1 RX power, calibration, and clock recovery: RX power-state and power-up timing fields, VCO calibration controls/timers/status, XAUI comma mask, RX LBERT control/error, CDR control/status, DPLL frequency and bound registers.
- Lane 1 RX adaptation and statistics: adaptation config registers 0-9, reset adaptation config, ATT/VGA/CTLE/DFE status, slicer controls, DFE VDAC offsets, adaptation reset, DAC control selection, adaptation CR bank address/data, and the first RX statistic controls through the partial `STAT_CTL1` group.

## Control Flow

There is no executable control flow in this chunk. The ordering is declarative and follows the hardware register database or generator order.

The implied runtime flow belongs to consumers outside this header:

1. Driver register helpers include these macros with matching register address definitions.
2. Callers compose a register value by shifting a field value by `__SHIFT` and masking it with `_MASK`, or extract fields from hardware reads with the same constants.
3. Override-enable fields select whether a software-provided value replaces normal hardware control for clocks, resets, TX/RX state, equalization, DCC DACs, or adaptation parameters.
4. Status/readback fields expose hardware state for analog calibration, power state, LBERT, CDR/DPLL, VCO calibration, adaptation, and RX statistics.

The lane 0 and lane 1 blocks are parallel hardware instances rather than branches. Lane 1 includes RX-side groups that are not visible in the lane 0 portion of this chunk because of the selected line range.

## State And Data Effects

The header itself mutates no state. Its constants describe bit layout for memory-mapped DPCS hardware registers.

State affected by downstream users includes:

- Shared analog CR1 state: MPLLB clock/output enables, reset, calibration, standby, PMIX selection, RTUNE behavior, bandgap and reference-regulator overrides, and analog status observations.
- Per-lane TX state: request/power-state/rate/width/data enables, MPLLB selection, TX disable/enable/beacon/nyquist controls, main/pre/post cursor values, TX slew, de-emphasis, termination, equalization, and HDMI mode overrides.
- Per-lane RX state: RX enable/standby/termination/equalization/CDR/DPLL/adaptation parameters, VCO calibration controls, slicer levels, DFE tap/status/VDAC offsets, and RX power-state timing.
- Diagnostics and counters: LBERT controls/errors, RX statistic pattern matching, statistic source/clock/control selections, sample counters, statistic counters, OCLA controls, and calibration/status readbacks.
- DCC and CR bank access: address/data fields and DAC selection/control/ack fields used by indirect low-level analog or calibration programming.

Many field names imply access policy, but the macro layer does not enforce it. `*_STATUS`, `*_STAT`, `*_ACK`, `*_DONE`, `*_BUSY`, and `*_OUT` fields are likely readback/status in consumers, while `*_OVRD_IN`, `*_OVRD_EN`, `*_RESET`, `*_EN`, `*_SEL`, and `*_CTL` fields are likely control inputs. The authoritative read/write semantics are outside this chunk.

## Dependencies

This chunk depends on the surrounding generated header for include guards, complete register groups, and consistency with the rest of the DPCS 4.2.2 macro namespace. It is only useful with companion register address definitions for the same ASIC block, typically in a related generated offset/address header.

Downstream dependencies are AMDGPU Display Core or PHY code paths that include this header directly or indirectly and pair these constants with register access helpers such as register-set, register-update, and register-get style macros.

The visible namespace depends on several cross-file or cross-section contracts:

- `DPCSSYS_CR1_*` register names must match corresponding address macros elsewhere.
- Every visible `__SHIFT` and `_MASK` pair must remain consistent for field packing and extraction.
- Lane 0 and lane 1 repeated groups should remain structurally aligned where the hardware instances are equivalent.
- Reserved masks such as `RESERVED_15_*` preserve the generated register layout and should not be repurposed without hardware database changes.

## Risks And Invariants

- The chunk starts and ends mid-register. A per-file merge must combine adjacent chunks to describe the full `MPLLB_OVRD_OUT_0` and `LANE1_DIG_RX_STAT_STAT_CTL1` groups.
- Manual edits are high risk because these generated macro names are compile-time API. Renaming a field breaks callers; changing a mask or shift silently changes hardware programming.
- A mismatched shift/mask pair can corrupt neighboring hardware fields. This is especially sensitive in packed 16-bit register layouts where many fields are adjacent one-bit override controls.
- Several fields control analog PHY behavior, PLL clocks, resets, calibration, CDR/DPLL, DFE, and TX equalization. Incorrect downstream use can cause link training failures, unstable clocks, or hard-to-debug display/PHY behavior.
- Reserved field masks are present throughout the chunk. Consumers should avoid writing arbitrary values into reserved bits unless existing register helpers preserve them or hardware documentation says otherwise.
- Status and clear/ack fields are not type-distinguished in this header. Driver code must know which fields are read-only, write-one-to-clear, latch/ack, or normal read/write.
- The `L` suffix and exact hexadecimal widths are part of the generated style and should be preserved for C preprocessor/type behavior.

## Unresolved Cross-Chunk References

- Lines 26292-26296 contain the `DPCSSYS_CR1_SUP_DIG_ANA_MPLLB_OVRD_OUT_0` comment and the first four shift macros, immediately before this chunk.
- Lines 28648-28652 contain the remaining masks for `DPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CTL1`, immediately after this chunk, followed by `DPCSSYS_CR1_LANE1_DIG_RX_STAT_SMPL_CNT1`.
- Earlier chunks likely contain preceding CR1 support analog/MPLLA definitions and any file-level include guard or generated-header boilerplate.
- Later chunks continue lane 1 RX statistic counters and any remaining DPCS register blocks.
- Companion offset/address headers and driver call sites that give semantic meaning to these shift/mask macros are outside this requested slice.
- The hardware register database or generator that produced this header is not visible here, so field access permissions and reset values cannot be verified from this chunk alone.
