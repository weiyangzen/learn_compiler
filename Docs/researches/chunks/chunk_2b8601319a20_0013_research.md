# Chunk Research: chunk_2b8601319a20_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 28652-31014

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header used by AMD display code. It contains C preprocessor field definitions for DisplayPort/PHY CR1 lane registers, not executable implementation. The range starts at the final mask of `DPCSSYS_CR1_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0`, continues through the remaining lane 1 analog TX/RX status and override blocks, then covers the beginning and most of the lane 2 CR1 register-field map through the first three shift macros of `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE`.

The visible content is entirely `#define` constants grouped by `//<register>` comments. It contributes 2,138 macro definitions across 226 visible register blocks. Each block defines `__SHIFT` and `MASK` constants for one register's bitfields.

## APIs And Data Defined

- The public API surface is generated macro data named like `DPCSSYS_CR1_LANE<n>_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR1_LANE<n>_<REGISTER>__<FIELD>_MASK`.
- The macros are meant to pair with indexed register offsets from `dpcs_4_2_0_offset.h`, for example `ixDPCSSYS_CR1_LANE1_DIG_ANA_RX_CAL`, `ixDPCSSYS_CR1_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0`, and `ixDPCSSYS_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0`.
- Lane 1 content in this slice covers analog TX equalization continuation, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ control, analog status, RX termination, MPHY and signal-detect overrides, TX DCC DAC overrides, TX measurement/power/ATB/misc/reserved registers, RX clock/CDR/slicer/power/squelch/calibration/ATB/reserved registers.
- Lane 2 content starts with ASIC override/input/output blocks, then includes TX and RX ASIC state fields, power-state definitions, DCC DAC controls, TX clock align and LBERT, RX power states and power-up timing, RX VCO calibration controls/status, RX alignment and LBERT, CDR/DPLL controls, adaptation controls/status, RX statistic/match/counter controls, MPHY low-speed PWM/termination timing, and analog TX/RX override/calibration blocks.
- Common field categories include enable bits, reset bits, data-rate fields, power-state fields (`P0`, `P0S`, `P1`, `P2`), override enable bits, calibration controls, self-clear disable bits, status/counter fields, reserved bit ranges, and readback/status fields.
- Masks use `L`-suffixed hexadecimal constants. Most registers in this chunk are 16-bit shaped, with masks such as `0x00008000L` or `0x0000FFFCL`; some related DPCS versions use shorter mask spelling, so local consumers should treat the exact spelling here as this ASIC header's generated contract.

## Control Flow

There is no runtime control flow in this chunk. Inclusion and use are compile-time only.

The typical consuming flow is:

1. A DCN/DPCS implementation includes `dpcs_4_2_0_offset.h` and this `dpcs_4_2_0_sh_mask.h` header.
2. Register helper macros paste a register token into offset, shift, and mask names.
3. Driver code reads or updates an indexed DPCS register with the `ixDPCSSYS_*` offset, then uses the `__SHIFT` and `_MASK` macros to extract or compose a field.
4. The resulting MMIO/register-index operation programs or observes lane PHY state.

This chunk therefore affects control flow indirectly. Incorrect shifts or masks can cause callers to write the wrong bitfields for link training, lane power sequencing, calibration, loopback/BERT, DPLL/CDR tuning, adaptation, or analog override programming.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for CR1 lane 1 and lane 2 DPCS registers.
- State represented here includes TX equalization and termination, RX CDR/VCO and DAC calibration, analog front-end gain/CTLE/slicer controls, PHY power state controls, DCC DAC controls, MPHY low-speed controls, adaptation engine configuration/status, CDR/DPLL configuration, RX statistics/counters, LBERT error controls, and ASIC-side override signals.
- `RESERVED*` fields are explicitly present. They are still part of the ABI surface because generated field macros may be used by diagnostics or register dump tooling, but consumers should normally avoid writing non-default values into reserved ranges.
- Several controls expose one-shot or self-clearing behavior through fields ending in `SELF_CLEAR_DISABLE`, such as term-code clocks, DAC controls, VCO tune clocks, phase-adjust clocks, and AFE update signals. The macros only describe bits; the required timing/sequence is outside this chunk.
- Lane 1 and lane 2 register families repeat similar analog field layouts. The lane number is part of the macro name and prevents token-pasting consumers from accidentally reusing lane 1 masks for lane 2 offsets.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this header together with `dpcs/dpcs_4_2_0_offset.h`, making these masks part of the DCN 3.1 resource build for Yellow Carp-era display hardware.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; this chunk's register comments correspond to `ixDPCSSYS_CR1_*` indexed offsets there.
- Register access depends on AMD display register helper infrastructure such as `reg_helper.h` and the broader DC resource/link encoder/PHY programming code that token-pastes register and field names.
- Closely related generated headers exist for DPCS 3.1.4, 4.2.2, and 4.2.3. They show similar register families, but this file remains the DPCS 4.2.0 contract and should not be mechanically substituted without ASIC validation.

## Risks And Invariants

- The primary invariant is exact hardware bitfield fidelity. A one-bit shift or mask error can silently alter a different PHY field while still compiling.
- Token-pasting consumers require exact macro names, including lane number, register block, field name, and `__SHIFT`/`_MASK` suffix. Renaming for readability would be a source break.
- Start and end boundaries are incomplete: line 28652 completes a register block begun before this chunk, and line 31014 starts a register block whose masks continue after this chunk. Chunk-local validators must not treat these as malformed by themselves.
- Lane 1 and lane 2 blocks are highly repetitive. Copy/paste or generator drift can compile cleanly while mapping a field to the wrong lane or wrong power/adaptation sub-block.
- Reserved masks often cover most of the 16-bit register. Update helpers must preserve reserved bits unless hardware documentation explicitly says otherwise.
- Self-clearing and calibration fields carry sequencing risk. The mask header does not encode wait conditions, polling requirements, or ordering constraints needed by safe hardware programming.
- Status and counter fields, such as VCO calibration status, CDR status, adaptation status, statistic counters, and LBERT error fields, may be read-only in hardware even though the header does not express access permissions.

## Unresolved Cross-Chunk References

- The `DPCSSYS_CR1_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0` shift macros and earlier masks are in the preceding chunk; this chunk only contains its `TX_EQ_OVRD_EN_MASK`.
- The masks for `DPCSSYS_CR1_LANE2_DIG_ANA_RX_ANA_SIGNALS_CHANGES_ENABLE` and subsequent lane 2 analog status/termination blocks are in the following chunk.
- The file prologue, include guard, license, and earlier DPCS lane 0/lane 1 definitions are outside this range.
- The generated offset values, default reset values, and any access-type metadata are not present in this chunk and must be resolved from neighboring generated DPCS headers or hardware register database sources.
- The runtime functions that sequence DPCS PHY programming are outside this header; this chunk cannot confirm whether every visible field is actively used by the driver or only exposed for completeness/register dumps.
