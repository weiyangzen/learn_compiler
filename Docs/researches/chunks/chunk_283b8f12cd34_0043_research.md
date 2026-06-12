# Chunk Research: chunk_283b8f12cd34_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 100180-102539

## Scope

This chunk is a generated AMDGPU DPCS 4.2.2 shift/mask header slice for `DPCSSYS_CR4_*` registers. It contains 2360 physical lines, 2141 preprocessor `#define`s, and 219 register-comment blocks. The definitions are not callable C APIs; they are compile-time constants used by register access helpers to pack and unpack bitfields.

The slice begins at `DPCSSYS_CR4_SUPX_DIG_RTUNE_CONFIG_CNT1` and ends inside the first raw lane PCS transmit override block, `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`. The next register block, `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN_1`, starts immediately after this chunk.

## API Surface

Every visible register field follows the generated naming pattern:

- `<register>__<field>__SHIFT` gives the least-significant bit index.
- `<register>__<field>_MASK` gives the already-positioned field mask, mostly as `0x...L` 16-bit values.

The chunk covers these major register families:

- CR4 supervisor/PHY-common fields: RTUNE timing and TX calibration code, MPLLA/MPLLB override outputs, RTUNE analog override/status, bandgap/ref-vreg override, and PMIX selection overrides.
- CR4 per-lane digital ASIC interface fields: lane loopback and ACJTAG controls; TX/RX override inputs and outputs; TX/RX live ASIC inputs and outputs; RX equalizer and CDR/VCO inputs; lane-master/other-lane clock/shift coordination; OCLA trigger/filter controls.
- TX power and calibration fields: TX P0/P0S/P1/P2 pstate power enables, timing counters, DCC CR-bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT controls.
- RX power, VCO, CDR, adaptation, and statistics fields: RX P0/P0S/P1/P2 pstates, RX power-up timings, VCO calibration controls/timings/status, XAUI comma mask, RX LBERT error/control, CDR controls/status, DPLL frequency/bounds, adaptation configuration/status, DAC control selectors, pattern match controls, sample/stat counters, and statistic stop controls.
- MPHY/analog override and status fields: MPHY RX PWM/termination/stable-count controls; digital-to-analog TX/RX override outputs for power, data rate, CDR/VCO, EQ, term code, calibration, DAC, AFE, slicer, scope, signal-change enables, status, MPHY, sigdet, and TX DCC DAC.
- Analog lane register fields: direct `DPCSSYS_CR4_LANEX_ANA_*` TX measurement/power/ATB/DCC/term/misc/reserved fields and RX clock/CDR/slicer/power/SQ/calibration/ATB fields.
- Raw memory and raw lane fields: 16-bit `DATA` fields for `RAWMEM_DIG_ROM_CMN0_B0_R0` and `RAWMEM_DIG_RAM_CMN0_B0_R0`, followed by the beginning of raw lane PCS TX override fields for pstate, low-power detect, width, rate, MPLL selection/enable, override enable, master MPLL state override, and TX async enable override.

## Control Flow

There is no runtime control flow in this chunk. The implied consumer flow is:

1. Include the DPCS 4.2.2 offset header and this shift/mask header.
2. Use the offset macro for a register address.
3. Use this chunk's `__SHIFT` and `_MASK` macros to construct masked writes or decode reads.
4. Rely on driver-side register access helpers for ordering, polling, and read-modify-write behavior.

The visible in-tree include site for the DPCS 4.2.2 offset/mask pair is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, which includes both `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.

## State and Data Model

The state described here is hardware state, not C storage. Most blocks expose 16-bit register layouts, often with full 0-15 bit coverage via functional fields plus `RESERVED`, `RSVD`, or `NC` placeholders.

Important state categories visible in this chunk include:

- Override state: many fields use paired value/enable semantics such as `*_OVRD_EN`, `*_OVRD_OUT`, `*_OVRD_IN`, `*_OVRD_VAL`, and direct `OVRD_SEL`. Consumers must generally set both a desired value field and its override-enable field to force hardware behavior.
- Power sequencing state: TX and RX pstate registers encode analog enable, clock enable, reset, serial/deserializer enable, CDR/VCO enable, calibration enable, data enable, and related timing fields for P0, P0S, P1, and P2.
- Calibration state: RTUNE, TX DCC, RX VCO, CDR, adaptation, DAC, slicer, term-code, ATB, and signal-detect fields expose calibration controls, clocks, counters, result/status bits, and force/skip/fast-start controls.
- Status and counter state: ACK/VALID/adaptation status, VCO FSM/result flags, CDR gain values, LBERT error count, sample count, statistic counters, pattern match settings, and analog status bits are laid out for polling or diagnostic reads.
- Raw memory/register-bank state: `RAWMEM` `DATA` fields and CR-bank `ADDR`/`DATA` pairs expose indirect or raw access windows where semantic interpretation depends on the addressed sub-block.

## Dependencies

This chunk depends on the rest of `dpcs_4_2_2_sh_mask.h` for the include guard and neighboring CR4 field definitions. It also depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` for the matching register address/offset macros. Without the offset header, these constants describe bit positions but not where to read or write them.

The macros are designed for AMDGPU/DCN register helper conventions used elsewhere in the driver tree. The header itself has no `#include`s, no types, and no inline functions.

Related generated DPCS headers for other revisions, such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_3_sh_mask.h`, contain homologous register families. They are useful for comparison but are not interchangeable contracts; bit positions, field presence, and suffix naming can drift by IP version.

## Risks

- Hardware-facing override fields can directly affect PLLs, clocks, resets, link training, TX/RX power sequencing, equalization, calibration, and loopback. Incorrect values can break display link bring-up or leave a lane in a forced diagnostic state.
- Many fields are paired enable/value controls. Setting only one side of a pair can produce no effect or force an unintended value.
- Reserved, `RSVD`, and `NC` fields are explicitly present as masks. Consumers should preserve these bits during read-modify-write unless hardware documentation says otherwise.
- Some logical values are split across registers, such as TX VCM hold timing, TX VBOOST timing, TX EQ leg pull fields, RX CDR/VCO load values, and RX pattern/mask fields. Treating only one fragment as the full value would truncate state.
- Several blocks expose self-clearing or clocked update behavior by name, for example term-code clocks, CDR frequency tune clocks, DCC DAC select/update/ack, sample counters, and statistic stop. The required write order and polling semantics are not defined in this header.
- The chunk contains raw memory and raw lane PCS access fields near the end. Those names imply lower-level or test-oriented access paths where normal driver abstractions may not validate values.

## Unresolved Cross-Chunk References

- The previous chunk contains earlier `DPCSSYS_CR4_SUPX_DIG_RTUNE_*` definitions, including `RTUNE_CONFIG_CNT0` and RTUNE status blocks that this chunk continues with `RTUNE_CONFIG_CNT1` and `RTUNE_TX_CAL_CODE`.
- This chunk ends after the mask for `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN__TX_ASYNC_EN_OVR_VAL`. The `TX_ASYNC_EN_OVR_EN_MASK` line and subsequent `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN_1` fields are in the next chunk.
- Address offsets, base instance mapping, access widths, reset values, legal enumerations, and required sequencing are outside this chunk. They require the paired offset header, consuming DCN/DPCS code, or hardware documentation.
- The generated lane pattern likely repeats for other CR instances and DPCS revisions. Cross-chunk and cross-file comparison is needed before assuming CR4 fields match CR0-CR3 or DPCS 4.2.0/4.2.3 layouts exactly.
