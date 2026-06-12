# Chunk Research: chunk_994e379b1d5e_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`
Line range: 7260-9646

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.3 register offset header. It contains preprocessor constants only: 2,383 `#define` lines that map DPCS indirect/indexed register names to hexadecimal offsets. There are no functions, structs, enums, local variables, includes, conditionals, or executable statements in this range.

The exported API surface is entirely macro-based. Each `ixDPCSSYS_*` name is a compile-time register index used by AMDGPU display code when constructing register tables or issuing indirect DPCS register accesses. The only non-`#define` content inside the requested range is the `dpcssys_cr3_rdpcstxcrind` address-block comment at lines 7673-7674.

## APIs And Data Defined

The chunk covers these macro families, in source order:

- `CR2_SUPX` tail, lines 7260-7342, offsets `0x8039-0x8096`: CR2 supervisor aggregate/common-lane tail registers for MPLL A/B charge pump ASIC inputs, analog prescaler, RTUNE, bandgap, MPLL analog controls, MPLL power/timer/calibration, spread-spectrum type, clock/reset power-up timers, RTUNE status/set values, analog override outputs, and analog status.
- `CR2_LANEX`, lines 7343-7545, offsets `0x9000-0x90ff`: CR2 lane template registers covering ASIC override/input/output windows, TX power states and DCC controls, TX clock alignment/LBERT, RX power states, RX VCO calibration, CDR/DPLL, RX adaptation/status counters, MPHY low-speed/PWM controls, analog TX/RX override outputs, AFE/CTLE/slicer/scope controls, status, TX analog controls, RX analog controls, and always-on analog controls.
- `CR2_RAWLANEX`, lines 7546-7670, offsets `0xe000-0xe0c8`: CR2 raw-lane template registers for PCS transfer/override controls, FSM fast calibration/adaptation/status, IRQ status/clear/mask controls, fast data capture controls and data, test/debug controls, OCLA registers, and debug bus controls.
- `CR3_SUP`, lines 7675-7813, offsets `0x0000-0x0096`: CR3 supervisor instance registers for ID code, refclk/MPLL override and ASIC inputs, MPLL SSC and power controls, analog MPLL/RTUNE/BG controls, clock/reset timers, RTUNE state, and analog override/status outputs.
- `CR3_LANE0`, `CR3_LANE1`, `CR3_LANE2`, and `CR3_LANE3`, lines 7814-8389, offsets `0x1000-0x13ef`: per-lane CR3 register blocks. `LANE0` and `LANE3` expose shorter lane subsets, while `LANE1` and `LANE2` include the fuller lane schema through RX analog/always-on controls. Families include ASIC override/input/output, TX power and DCC, RX power/VCO/CDR/DPLL, RX adaptation/status counters, MPHY controls, analog TX/RX overrides, and analog TX/RX/AON control registers.
- `CR3_RAWCMN`, lines 8390-8441, offsets `0x2000-0x2040`: CR3 raw common block registers for common controls, state machine, initialization controls, OCLA, bandgap/bias/PLL calibration, RCAL calibration, TX/RX common controls, and test/debug monitors.
- `CR3_RAWLANE0` through `CR3_RAWLANE3`, lines 8442-8941, offsets `0x3000-0x33c8`: four CR3 raw-lane register blocks with repeated PCS, FSM, IRQ, fast data capture, test/debug, OCLA, and debug bus controls.
- `CR3_RAWAONLANE0` through `CR3_RAWAONLANE3`, lines 8942-9269, offsets `0x4000-0x4351`: always-on raw-lane register blocks for RX AFE adaptation/calibration, AFE status, RX PI/DFE/offset controls, signal detect, DCC comparator, RX power-down, and always-on debug/test controls.
- `CR3_RAWAONLANEX`, lines 9270-9351, offsets `0x7000-0x7051`: template form of the same always-on raw-lane schema.
- `CR3_SUPX`, lines 9352-9490, offsets `0x8000-0x8096`: template form of the CR3 supervisor/common-lane schema.
- `CR3_LANEX` partial, lines 9491-9646, offsets `0x9000-0x90b5`: beginning and middle of the CR3 lane-template schema, through RX analog slicer controls. The remainder of this template continues after the requested range.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor content is also unconditional inside the requested range: there are no `#if`, `#ifdef`, `#include`, or `#undef` directives here.

The only ordering is generated hardware-register-map ordering. Consumer code supplies behavior by expanding these names through DPCS register-list macros and AMD display register helper infrastructure. In DCN 3.1.6 resource code, this header is included with `dpcs_4_2_3_sh_mask.h`; DPCS register list macros feed structures such as link encoder and HPO DP link encoder register tables.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver state, take locks, or define storage.

The constants indirectly affect hardware state wherever consumers use them to form DPCS register addresses or indirect register indices:

- Supervisor/common-lane constants select registers for MPLL setup, spread spectrum, RTUNE, clock/reset timing, bandgap, analog override, and analog status paths.
- Lane constants select TX/RX power-state, DCC, clock alignment, LBERT, RX VCO/CDR/DPLL, adaptation, MPHY, and analog control/status registers for individual or template lanes.
- Raw common/lane constants select lower-level PCS/FSM/IRQ/debug/test/OCLA paths used for calibration, adaptation, reset/interrupt handling, and diagnostics.
- Always-on raw-lane constants select AFE/DFE/signal-detect/power/debug controls that may remain relevant across lane power transitions.

If a value is wrong while the macro name still compiles, the failure mode is silent misaddressing of hardware registers rather than a local C type or syntax error.

## Dependencies

Visible and inferred dependencies:

- The file-level include guard, license, earlier address-block comments, and earlier offset definitions are outside this chunk. The header defines only names; it depends on generated ASIC register data for correctness.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h` is the matching shift/mask header included beside this offset header by DCN 3.1.6 display resource code.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header and defines `DPCS_BASE__INST0_SEG*` constants. It uses DPCS-related register-list macros such as `DPCS_DCN31_REG_LIST`, `DPCS_DCN31_MASK_SH_LIST`, and `DCN3_1_RDPCSTX_REG_LIST` to populate display link/HPO DP encoder register structures.
- Register helper macros in the display stack combine generated register offsets, base-index/base-segment constants, and shift/mask values. This chunk provides only the indirect/index register constants, not access sequencing or field layout.
- Runtime meaning also depends on hardware documentation and on source files that decide when to program MPLL, RTUNE, TX/RX power, adaptation, calibration, IRQ, debug, and analog override registers.

## Risks And Invariants

- Boundary risk: the chunk starts at line 7260 inside `CR2_SUPX`. The earlier `CR2_SUPX` ID, refclk/MPLL override, SSC, and ASIC input definitions begin before the requested range.
- Boundary risk: the chunk ends at line 9646 inside `CR3_LANEX`. The remaining CR3 lane-template analog status, RX term, MPHY, signal-detect, DCC, TX analog, RX analog, and AON registers continue after the requested range.
- Repeated instance families must stay mechanically aligned. `CR3_LANE0-3`, `CR3_RAWLANE0-3`, `CR3_RAWAONLANE0-3`, and their `LANEX`/`RAWLANEX`/`RAWAONLANEX` templates differ mainly by prefix and base offset. A copy/generation error can route one logical lane's programming to another lane or to the wrong template window.
- Shorter per-lane blocks are visible for `CR3_LANE0` and `CR3_LANE3` in this range, while `CR3_LANE1`, `CR3_LANE2`, and `CR3_LANEX` expose larger schemas. Consumers must not assume each per-lane instance has identical visible coverage solely from this chunk.
- Address spaces are segmented by convention: supervisor/common blocks use low and `0x8000` ranges, regular lanes use `0x1000-0x13ff` and `0x9000`, raw lanes use `0x3000-0x33ff` and `0xe000`, and always-on raw lanes use `0x4000-0x43ff` and `0x7000`. Collapsing or normalizing these constants without preserving the segment semantics would break indirect access.
- Many register names imply write-sensitive behavior: override inputs, power-state controls, reset/IRQ clear registers, calibration controls, DCC DAC/ack/address registers, and debug/OCLA controls. This header does not encode access width, read/write permissions, write-one-to-clear semantics, polling requirements, or required delays.
- The `ixDPCSSYS_*` macro namespace is global after inclusion. Including incompatible ASIC offset headers in the same translation unit could create macro redefinition conflicts or silently select the wrong ASIC family.

## Unresolved Cross-Chunk References

- Earlier `CR2_SUPX` definitions immediately before line 7260 are needed for the complete CR2 supervisor/common-lane register map.
- Later `CR3_LANEX` definitions after line 9646 are needed for the complete CR3 lane-template register map.
- File-level header prologue, include guard opening, initial DPCS address blocks, later DPCS blocks, and final `#endif` are outside this line range.
- Matching field shift/mask definitions are in `dpcs_4_2_3_sh_mask.h`, not this offset chunk.
- The register-list macro definitions that consume these `ixDPCSSYS_*` names are outside this chunk, in display/link encoder header infrastructure and DCN 3.1.6 resource code.
- Actual runtime sequencing for link encoder setup, HPO DP link programming, MPLL/RTUNE calibration, lane power transitions, adaptation, interrupts, and debug capture is resolved by driver C sources and hardware documentation rather than by this generated offset header.
