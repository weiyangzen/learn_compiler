# Chunk Research: chunk_e7194c780276_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 88208-90565

## Scope

This chunk is a generated DPCS 4.2.0 shift/mask header slice for `DPCSSYS_CR4` lane PHY registers. It contains only C preprocessor constants: register comment groups followed by paired `__SHIFT` and `_MASK` macros for bitfields. There are no functions, structs, enums, executable statements, or include-guard transitions in this range.

The range starts at `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS2`, after earlier lane 1 analog RX/ATB context, and ends at the complete `DPCSSYS_CR4_LANE3_DIG_ASIC_LANE_ASIC_IN` group. It contains 217 register comment groups and 2,141 `#define` directives.

## APIs And Data Defined

- The API surface is the generated macro namespace `DPCSSYS_CR4_*__<FIELD>__SHIFT` and `DPCSSYS_CR4_*__<FIELD>_MASK`.
- Each group describes fields in a named indexed DPCS register. Most masks are formatted as 32-bit-looking hexadecimal constants with an `L` suffix, while the visible fields themselves generally occupy a 16-bit register layout.
- These macros are meant to be paired with address/index macros from `dpcs_4_2_0_offset.h`, for example `ixDPCSSYS_CR4_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0`, `ixDPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0`, and `ixDPCSSYS_CR4_LANE3_DIG_ASIC_LANE_OVRD_IN`.
- Reserved and not-connected fields are explicitly represented with names such as `RESERVED_15_8`, `RESERVED_15_4`, `NC7`, and `NC7_0`. They are generated layout markers, not ordinary feature controls.

Major visible register families:

- Lane 1 analog RX ATB tail: `ANA_RX_ATB_MEAS2` through `MEAS4`, `ANA_RX_ATB_FRC`, and `ANA_RX_RESERVED1`.
- Lane 2 digital ASIC override and observation registers: lane override input; TX override inputs 0-5 and outputs; RX override inputs 0-6, RX EQ override inputs, RX override output; ASIC lane/TX/RX/EQ/CDR/VCO in/out views; OCLA; and status/handshake fields such as `ACK`, `TX_ACK`, `DETRX_RESULT`, `ADAPT_STS`, async data, squelch weak-keep, and override enable bits.
- Lane 2 TX power and calibration control: TX P-state controls for `P0`, `P0S`, `P1`, and `P2`; TX power-up timing registers; DCC CR-bank address/data; DCC DAC control/range/select/ack/address; TX clock alignment; and TX LBERT control.
- Lane 2 RX power, VCO calibration, CDR, DPLL, adaptation, and statistics: RX P-state and power-up timers, VCO calibration controls/timers/status, RX alignment and LBERT, CDR controls/status, DPLL frequency and bounds, adaptation config/status/reset/DAC controls, statistic load/mask/match/control/sample/counter/stop registers, and calibration comparator clock controls.
- Lane 2 digital-to-analog override/status bridge: MPHY RX PWM/termination/stable-count controls; analog TX override, term-code, equalization, RX control/power/VCO/calibration/DAC/AFE/CTLE/scope/slicer/IQ/phase/signal-change/status, MPHY, signal-detect, and TX DCC/DAC override outputs.
- Lane 2 analog TX/RX register views: TX measurement, power, alternate bus, ATB, DCC DAC/control, termination, override clock, misc/reserved; RX clock/CDR/deserializer/slicer/power/squelch/calibration/ATB/regref and reserved controls.
- Lane 3 beginning: digital ASIC lane override, TX override inputs 0-4, TX override output, RX override output 0, and lane ASIC input. Full lane 3 programming continues after this chunk.

## Control Flow

There is no runtime control flow in this chunk. The consuming flow is compile-time macro expansion:

1. AMD display code includes the DPCS offset header and this shift/mask header for a supported ASIC family.
2. Register helper macros select an indexed register address such as an `ixDPCSSYS_CR4_*` constant.
3. Field helpers combine the selected register with the generated `__SHIFT` and `_MASK` macros to pack values, isolate read fields, or perform read-modify-write updates.
4. The resulting MMIO or indexed-register operation programs or observes PHY lane state.

Incorrect values in this chunk alter control flow only indirectly, by causing consumers to write or read the wrong hardware bits. A bad shift moves a value to the wrong field, a bad mask can overwrite adjacent or reserved bits, and a bad prefix can make token-pasted register access target the wrong lane or fail to compile.

## State And Data Effects

- The header does not mutate software state by itself.
- The constants describe mutable CR4 lane hardware state for TX/RX link bring-up, power sequencing, resets, PLL/CDR/VCO behavior, adaptation, equalization, termination, DCC/DAC calibration, analog test-bus routing, signal detect, LBERT, statistics, and diagnostic observation.
- Many fields follow a value-plus-enable convention, especially names ending in `*_OVRD_EN`, `*_OVRD`, `*_FORCE`, or paired override input/output groups. The macros do not enforce the required sequencing between value fields and enable bits.
- P-state groups encode power-domain state for analog reference generation, clocking, reset, serializer/data enablement, RX detection, DCC compensation calibration, and PHY sub-block power-down behavior.
- Status and counter groups such as `*_STAT_*`, `*_ACK`, `*_DONE`, `*_ERR`, `*_CNT_*`, `*_ASIC_OUT`, and `*_OVRD_OUT` are likely read/observe paths, while override, control, reset, calibration, and timing groups are likely write/update paths. Access permissions and sticky/self-clearing behavior are not encoded here.

## Dependencies

- The direct include site visible in this tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which includes both `dpcs/dpcs_4_2_0_offset.h` and this `dpcs/dpcs_4_2_0_sh_mask.h`.
- The required paired address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`. Matching CR4 lane 2 and lane 3 offsets are also visible in nearby generated DPCS variants such as `dpcs_4_2_2_offset.h` and `dpcs_4_2_3_offset.h`.
- Runtime use depends on AMD display register helper infrastructure that token-pastes register and field names, performs indexed-register access, and supplies read/modify/write wrappers.
- Semantic validation depends on the external hardware register database or generator that produced this header. This chunk provides names, shifts, and masks only; it does not provide reset values, access type, legal value ranges, timing requirements, or programming recipes.

## Risks And Invariants

- Numeric fidelity is the main invariant. These macros are hardware ABI data, so a one-bit error can silently misprogram a PHY lane.
- Field pairs should remain consistent: each field normally has both a `__SHIFT` and a `_MASK` macro with the same register and field prefix.
- Topology prefixes are part of the contract. Confusing `LANE1`, `LANE2`, `LANE3`, `DIG`, `ANA`, `ASIC`, `PWRCTL`, `ADPTCTL`, or CR instance `CR4` can compile if another similarly named macro exists but access the wrong lane/block.
- Reserved and `NC*` masks should be preserved by consumers unless hardware documentation explicitly allows writing them. Several reserved fields cover large high-bit regions.
- Override and calibration fields are risk-sensitive. Reset overrides, lane loopback, power overrides, P-state controls, PLL/CDR/VCO controls, DPLL bounds, adaptation resets, DAC/DCC settings, signal-detect overrides, and analog test-bus selections can affect link stability, signal integrity, and power sequencing.
- The same macro style is used for write controls, read status, counters, and reserved fields. Callers must know the external register semantics before writing.
- The file is generated and very large. Manual edits risk divergence from the paired offset header, sibling DPCS revisions, and the original silicon register source.

## Unresolved Cross-Chunk References

- Lines before 88208 contain the beginning of lane 1 analog RX/ATB context, including `DPCSSYS_CR4_LANE1_ANA_RX_ATB_MEAS1` and earlier lane 1 RX calibration/register-reference fields.
- Lines after 90565 continue lane 3 with `DPCSSYS_CR4_LANE3_DIG_ASIC_TX_ASIC_IN_0` and later lane 3 digital/analog register definitions.
- Offset/address definitions are outside this chunk and must be read from `dpcs_4_2_0_offset.h`.
- Runtime programming sequences for TX/RX power state transitions, DCC/DAC calibration, RX adaptation, CDR/VCO setup, DPLL bounds, statistics collection, analog overrides, and signal-detect handling are implemented outside this generated header.
- Access permissions, reset values, valid field encodings, reserved-bit policy, and cross-lane duplication rules are not visible in this chunk.
