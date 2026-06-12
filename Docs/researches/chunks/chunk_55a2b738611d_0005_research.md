# Chunk Research: chunk_55a2b738611d_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 9588-11946

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.0 register shift/mask header. It contains only preprocessor constants for register bitfield shifts and masks; there are no functions, structs, enums, executable statements, storage objects, or preprocessor conditionals in the requested range.

The range contains 2,141 `#define` lines grouped by 218 `//DPCSSYS...` register comments. The visible definitions mostly cover DPCSSYS CR0 lane 2, with a small boundary tail from lane 1 at the start and the first lane 3 register at the end.

## APIs And Data Defined

The exported API is the macro naming convention:

- `DPCSSYS_CR0_<REGISTER>__<FIELD>__SHIFT`: bit position for a register field.
- `DPCSSYS_CR0_<REGISTER>__<FIELD>_MASK`: mask for the same register field.

Major visible register families:

- Lane 1 analog RX tail: the chunk begins with masks for `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2`, then defines lane 1 RX CDR/deserializer, slicer control, RX power controls, signal-quality controls, calibration muxes, ATB/regref measurement fields, ATB force fields, and a reserved RX register.
- Lane 2 digital ASIC override and observation fields: `LANE_OVRD_IN`, TX/RX override inputs and outputs, TX/RX ASIC input/output mirrors, EQ override inputs, CDR/VCO ASIC inputs, lane-master/shift/repeater control, OCLA, and related handshake/status fields.
- Lane 2 TX digital power and training support: TX P-state programming for P0/P0S/P1/P2, TX power-up timing fields, TX DCC CR bank access, DAC controls/range/select/ack/address, TX clock alignment, and TX LBERT controls.
- Lane 2 RX digital power, calibration, and clock-data recovery: RX P-state fields for P0/P0S/P1/P2, RX power-up timing, VCO calibration controls/timing/status, XAUI comma mask, RX LBERT status, CDR controls, DPLL frequency and bounds.
- Lane 2 RX adaptation and statistics: ADPT configuration registers 0-9, adaptation reset masks, ATT/VGA/CTLE/DFE tap status masks, DFE data/error VDAC offsets, slicer controls, DAC control selects, CR bank access, stat pattern matching, sample/stat counters 0-6, calibration compare clock control, and statistic stop control.
- Lane 2 MPHY and digital-to-analog override outputs: MPHY RX PWM/termination/stable-count controls; digital ANA TX/RX override outputs for TX clocks, termination, equalization, RX control/power/VCO/calibration, AFE, scope, slicer, IQ phase, DAC update, status, RX termination, MPHY, signal detect, TX DCC DAC, and TX fast-start/loopback/ACJTAG.
- Lane 2 analog TX/RX controls: analog TX override measurement, power override, alternate bus, ATB measurements, DCC DAC controls, termination code/control, clock overrides, TX misc/reserved fields, RX clocks, CDR/deserializer, slicer, RX power, signal-quality, calibration, ATB/regref measurement, ATB force, and a reserved RX register.
- Lane 3 boundary start: the last visible group defines `DPCSSYS_CR0_LANE3_DIG_ASIC_LANE_OVRD_IN` shifts and masks only.

The values are literal bit positions and masks, commonly 16-bit-wide register masks with reserved high bits represented explicitly as `RESERVED_*` or `NC*` fields.

## Control Flow

There is no runtime control flow. The only ordering is the generated register-map order:

1. Finish the lane 1 analog RX register block already opened before this chunk.
2. Define the main lane 2 digital ASIC, TX power, RX power, VCO, CDR, adaptation, statistics, MPHY, and digital-to-analog bridge field metadata.
3. Define the lane 2 analog TX and RX field metadata.
4. Start the lane 3 digital ASIC block.

Any real sequencing, polling, delay, or lock ordering is in consumer driver code. This header only supplies constants used by register helper macros and MMIO/indirect-register accessors.

## State And Data Effects

This chunk has no direct side effects. It does not read or write hardware, allocate memory, mutate driver state, or perform synchronization.

The constants indirectly affect hardware programming when included by AMDGPU display code. If a consumer uses a `_SHIFT`/`_MASK` pair from this chunk with the corresponding DPCS offset macro, it can encode or decode fields controlling lane 2 link bring-up, TX/RX power state, analog enable/reset state, CDR and DPLL behavior, VCO calibration, signal detect thresholds, equalization/adaptation coefficients, test/error counters, and analog test-bus measurement routing.

The visible fields include both control fields and status fields. Examples include enable/override/reset fields such as `*_OVRD_EN`, `*_RESET`, `*_CLK_EN`, `*_DATA_EN`, `*_PSTATE`, and `*_RATE`, plus status/readback fields such as `*_ACK`, `*_VALID`, `*_CAL_DONE`, `*_FSM_STATE`, `*_ADPT_CODE`, and statistic counters.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h` provides matching `ixDPCSSYS...` register-address macros. This chunk supplies only bit layouts, not register offsets.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs_4_2_0_offset.h` and this `dpcs_4_2_0_sh_mask.h`, making DCN 3.1 resource/register table code a direct in-tree consumer.
- AMD display register helper infrastructure depends on the generated `_SHIFT` and `_MASK` naming convention to compose fields safely through macros such as set/get field helpers.
- Hardware register database generation is an external dependency. The file structure and repeated lane patterns indicate generated metadata; local code alone does not prove each field value matches silicon documentation.
- These field macros are meaningful only with the DPCS 4.2.0 register map and compatible ASIC/IP versions. Neighboring files such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and older DPCS headers expose similar names for other hardware revisions.

## Risks And Invariants

- Boundary risk: line 9588 starts inside `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2`. The corresponding `_SHIFT` definitions and comment start before this chunk, so this range is not self-contained for that register.
- Boundary risk: line 11946 ends after `DPCSSYS_CR0_LANE3_DIG_ASIC_LANE_OVRD_IN`. The following lane 3 TX override block starts at line 11947, so the lane 3 section is only a one-register prefix in this chunk.
- Each logical field normally has a `_SHIFT` macro paired with a `_MASK` macro. Consumers assume the pair describes the same bit range. Any mismatch can corrupt neighboring fields during read-modify-write operations.
- Reserved and `NC` fields are explicitly masked. Consumer code should not treat those fields as programmable behavior unless hardware documentation says otherwise.
- The chunk is heavily repetitive across lane families. Generation or copy/paste errors are hard to spot because lane 1, lane 2, and lane 3 blocks differ mainly by lane number while many field names and masks repeat.
- Lane 2 controls are hardware-critical. Incorrect masks can affect link training, CDR lock, VCO calibration, TX/RX power sequencing, DFE/CTLE adaptation, signal detect, loopback, test-bus selection, and analog calibration.
- Some masks span non-byte-aligned or split logical fields, such as values split across multiple registers or low/high bit groups. Consumers must combine only fields documented to be combined.
- Macro names live in the global preprocessor namespace after inclusion. Including incompatible DPCS revision headers in the same translation unit could cause duplicate definitions or silently select the wrong layout.

## Unresolved Cross-Chunk References

- The file header, include guard, address-block comments, and earlier CR0/CR1/lane 0/lane 1 register groups are before this chunk.
- The `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2` `_SHIFT` definitions immediately precede line 9588, while its `_MASK` definitions begin this chunk.
- Full lane 1 context for the analog RX tail, including corresponding TX and earlier RX fields, is outside this chunk.
- The lane 3 digital ASIC block continues after this chunk with `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_0` and later lane 3 digital/analog definitions.
- The final `#endif` and any later file-level structure are outside the requested range.
- Semantics for legal field values, reset defaults, write-one-to-clear behavior, timing constraints, and required hardware programming sequences are not encoded in this header slice and must be resolved from consumer code or hardware documentation.
