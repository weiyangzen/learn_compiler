# Chunk Research: chunk_2d0c646dd16a_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`
Line range: 7249-9635

## Scope

This chunk is a generated-style slice of the DPCS 4.2.0 register offset header. It defines indexed DPCS register offset macros under the `ixDPCSSYS_*` namespace. There are no functions, structs, enums, storage definitions, preprocessor conditionals, or executable statements in this range.

The requested range spans 2,387 physical lines and contains 2,383 `#define` entries. Four visible non-define lines are blank/comment boundary lines around the transition from the CR2 block into the CR3 block. The chunk begins in the middle of the CR2 `SUPX` register family and ends in the CR3 `LANEX` analog/DIG analog register family.

## APIs And Data Defined

The API exported by this chunk is a flat set of preprocessor constants:

- `ixDPCSSYS_CR2_*`: DPCS CR2 indirect/register-map offsets. This chunk contains 395 visible CR2 macros.
- `ixDPCSSYS_CR3_*`: DPCS CR3 indirect/register-map offsets. This chunk contains 1,988 visible CR3 macros.

Major CR2 families visible in this range:

- Partial `CR2_SUPX` tail, covering MPLLA/MPLLB analog controls, MPLL power-control/status/timing/calibration registers, spread-spectrum type, clock/reset power-up timings, RTUNE configuration/status, and digital-to-analog override/status outputs.
- `CR2_LANEX` aggregate lane aliases, covering ASIC override/input/output registers, TX/RX power states and power-up timing, TX DCC DAC controls, TX clock alignment and LBERT, RX VCO calibration, CDR/DPLL controls, RX adaptation controls/status, RX statistics, MPHY controls, digital analog override/status registers, and analog TX/RX lane controls.
- `CR2_RAWMEM` ROM/RAM entries at `0xa000` and `0xc000`.
- `CR2_RAWLANEX` raw lane aliases, covering PCS transfer/ATE/PMD/FIFO/BIST controls, FSM status/control, IRQ mask/status/ack, PMA control, TX/RX diagnostics, and loopback/test controls.

Major CR3 families visible in this range:

- `CR3_SUP`, starting at line 7648 after the `addressBlock: dpcssys_cr3_rdpcstxcrind` comment. This block starts at base address `0x0` and covers IDCODE, refclk override, MPLLA/MPLLB override/ASIC inputs, prescaler/supervisor/lane-level controls, analog prescaler/RTUNE/bandgap/switch/MPLL controls, MPLL power-control/status/timing/calibration, clock/reset power-up timing, RTUNE status/configuration, and digital analog override/status outputs.
- Per-lane `CR3_LANE0` through `CR3_LANE3` blocks. The even-numbered visible lane shapes differ by lane: lanes 1 and 2 include the fuller RX/adaptation/statistics/MPHY/analog RX set, while lanes 0 and 3 have shorter visible RX and analog coverage in this slice. TX power, TX DCC, TX clock alignment, and LBERT definitions are present for all four lanes.
- `CR3_RAWCMN`, covering common raw controls for MPLL, supervisor analog overrides, PCS raw ID, firmware IDs, SRAM init status, OCLA, and AON common RTUNE/resistance/vref/power-gating values.
- `CR3_RAWLANE0` through `CR3_RAWLANE3`, each with raw PCS/FSM/IRQ/PMA/TX/RX register offsets in a regular lane-strided layout.
- `CR3_RAWAONLANE0` through `CR3_RAWAONLANE3` and `CR3_RAWAONLANEX`, covering always-on lane AFE, RX, DFE, MPLL, fast coefficient/calibration, ADPT, TXRX, stats, CAL, TX, SIGDET, firmware, and lane-common control/status offsets.
- `CR3_SUPX`, a high-address alias of the CR3 supervisor/common space beginning at `0x8000`, mirroring the non-X supervisor naming with `SUPX` prefixes and including MPLL/clock/RTUNE/analog override sections.
- `CR3_LANEX` aggregate lane aliases from `0x9000` through the chunk end, covering ASIC, TX, RX, MPHY, and digital analog override/status registers, ending at `ixDPCSSYS_CR3_LANEX_ANA_TX_OVRD_MEAS`.

Offset values are numeric constants only. This header slice does not define field masks, shifts, access types, reset values, or register sequencing rules.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Continue the already-open `CR2_SUPX` block at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR3`.
2. Define CR2 `SUPX`, `LANEX`, `RAWMEM`, and `RAWLANEX` offsets.
3. Start the CR3 address block at line 7646 and define CR3 `SUP`, lane, raw common, raw lane, raw AON lane, `SUPX`, and `LANEX` offsets.
4. Stop at the first CR3 `LANEX` analog TX measurement macro.

Runtime control flow is entirely in consumers that include this header and pass these offsets to AMDGPU register access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate driver state, acquire locks, read hardware, or write hardware.

The macros indirectly affect hardware state when used by DPCS/DPCSSYS programming code. The covered registers touch PLLs, spread-spectrum clocking, clock/reset timers, RTUNE, TX/RX lane power states, TX DCC calibration, RX VCO/CDR/DPLL/adaptation, LBERT, MPHY, PCS/FSM/IRQ/PMA raw controls, raw always-on lane calibration and firmware/status paths, and analog override/status surfaces. Wrong constants in this chunk would point register accessors at incorrect offsets within the DPCS indirect address space.

## Dependencies

Visible and inferred dependencies:

- `dpcs_4_2_0_sh_mask.h` is the matching shift/mask companion for field-level definitions. This offset chunk only supplies register addresses.
- AMDGPU display/DCN code that includes DPCS 4.2.0 register headers depends on the `ixDPCSSYS_*` macro names to program DPCS/DPCSSYS hardware through indirect register accessors.
- The file-level include guard, license, and broader generated-header context are outside this chunk but required for safe inclusion in C translation units.
- Hardware register database generation is an external dependency. Source inspection alone cannot prove that a constant matches ASIC documentation or silicon behavior.
- Consumers must combine the correct CR instance (`CR2` versus `CR3`), scope (`SUP`, `SUPX`, `LANE<n>`, `LANEX`, `RAW*`), and matching mask/shift definitions. The namespace encodes those distinctions but does not enforce them.

## Risks And Invariants

- Boundary risk: line 7249 starts at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR3`; earlier `CR2_SUPX` IDCODE, refclk, MPLLA/MPLLB override, ASIC input, bandgap, and earlier MPLLA analog controls are before this chunk.
- Boundary risk: line 9635 ends at `ixDPCSSYS_CR3_LANEX_ANA_TX_OVRD_MEAS`; additional CR3 `LANEX` analog TX/RX or later register families may follow in the next chunk.
- The CR2 and CR3 blocks reuse many suffixes with different prefixes and sometimes different base ranges. Accidentally substituting `CR2_*` for `CR3_*`, or `SUP*` for `LANE*`/`LANEX*`, would compile but target a different register-map region.
- The generated layout is highly repetitive. Lane instance offsets generally follow predictable strides such as `CR3_LANE1` at `0x11xx`, `CR3_LANE2` at `0x12xx`, raw lanes at `0x30xx` through `0x33xx`, and raw AON lanes at `0x40xx` through `0x43xx`. Copy/generation errors are hard to spot by name alone.
- Aggregate `LANEX` and `RAW*LANEX` aliases sit at separate high ranges (`0x90xx`, `0xe0xx`, `0x70xx`) and are not interchangeable with concrete lane instance registers.
- Many registers are overrides, status, calibration, firmware ID, IRQ, and power/clock controls. Incorrect offsets can break link bring-up, PLL lock, RX adaptation, calibration, interrupt handling, lane power transitions, or diagnostic/test paths.
- Reserved macros are present in analog blocks. Their names expose reserved offsets but not safe access semantics; consumers should not infer writability from the presence of a macro.
- Because these are preprocessor symbols, namespace collisions with other ASIC-family offset headers are possible if incompatible generated headers are included into the same translation unit.

## Unresolved Cross-Chunk References

- The start of the `CR2_SUPX` block is before this chunk, including the address-block comment for CR2 and early `SUPX` supervisor/digital/analog definitions.
- The file prologue, include guard, and any includes or comments explaining generation are outside this range.
- The continuation after `ixDPCSSYS_CR3_LANEX_ANA_TX_OVRD_MEAS` is outside this chunk, so the complete trailing CR3 `LANEX`/later-family coverage cannot be confirmed here.
- Field meanings, masks, shifts, access permissions, reset values, polling requirements, and write sequencing require the matching shift/mask header, consumer code, and hardware documentation.
- This chunk alone cannot identify which call sites consume each macro or which registers are safe for normal driver programming versus diagnostics, bring-up, or firmware-controlled flows.
