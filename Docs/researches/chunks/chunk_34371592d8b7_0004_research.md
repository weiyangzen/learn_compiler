# Chunk Research: chunk_34371592d8b7_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`
Line range: 7246-9632

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.2 register offset header. It exports DPCS indirect-register address constants for CR2 and CR3 DisplayPort/PHY register windows. There are no functions, structs, enums, storage objects, executable statements, include directives, or local preprocessor conditionals in this line range.

The range contains 2,383 visible `#define` lines. All visible exports are `ixDPCSSYS_*` indirect-address offsets; no matching `_BASE_IDX` macros appear in this chunk because these are not direct `reg*`/`mm*` SOC register aliases. The chunk starts mid-CR2 support/broadcast analog sequence at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR3` and stops at the first CR3 generic-lane analog TX measurement register, before the rest of CR3 `LANEX_ANA` and `RAWLANEX` continues.

## APIs And Data Defined

The API surface is a macro namespace consumed by AMDGPU display/DPCS register access code:

- `ixDPCSSYS_CR2_*`: tail of the CR2 indirect register map, covering support/broadcast PLL, generic lane, raw memory, and generic raw-lane offsets.
- `ixDPCSSYS_CR3_*`: beginning and most of the CR3 indirect register map, covering supervisor/common, addressed lanes 0-3, raw common, raw per-lane, always-on per-lane, always-on generic lane, support/broadcast supervisor, and generic lane offsets.
- Numeric values are 16-bit-style indirect offsets such as `0x804e`, `0x9000`, `0xe0c8`, not physical MMIO offsets by themselves.

Major visible register families:

- Lines 7246-7310 finish the CR2 `SUPX` supervisor/broadcast region at `0x804e-0x8096`: MPLLA/MPLLB analog control tails, MPLL digital power-control/status/timer/calibration registers, SSC spread-type controls, bandgap/ref clock power-up timing, RTUNE configuration/status, and analog override/status outputs.
- Lines 7311-7513 define CR2 `LANEX` generic-lane digital and analog windows at `0x9000-0x90ff`: ASIC override/input/output registers, TX/RX power states and timers, DCC controls, RX VCO/CDR/adaptation/status machinery, MPHY controls, analog TX/RX override/status registers, signal-detect overrides, TX DCC override outputs, and analog TX/RX controls.
- Lines 7514-7640 define CR2 `RAWMEM` and `RAWLANEX` windows: raw common ROM/RAM offsets at `0xa000`/`0xc000`, then generic raw-lane PCS transfer, FSM, IRQ, PMA transfer, TX control, RX control, and ATE/master-MPLL loop offsets through `0xe0c8`.
- Lines 7643-7783 start the `dpcssys_cr3_rdpcstxcrind` address block and define CR3 supervisor/common offsets at `0x0000-0x0096`: ID code, refclk and MPLLA/MPLLB overrides, SSC parameters, ASIC inputs, analog bandgap/prescaler/RTUNE/MPLL controls, MPLL power-control/status/timer/calibration, analog DAC outputs, and analog override/status outputs.
- Lines 7784-8359 define CR3 addressed-lane windows. Lanes 0 and 3 expose smaller subsets focused on ASIC, TX power, RX power/VCO, RX status, MPHY, and analog TX entries; lanes 1 and 2 expose fuller digital and analog lane maps through RX analog controls. Address windows use `0x1000`, `0x1100`, `0x1200`, and `0x1300` families.
- Lines 8360-8411 define CR3 `RAWCMN` common raw digital offsets at `0x2000-0x2040`, including common control, fast flags, clock status, MPLL disable/clock control, initialization done flags, bandgap/RTUNE outputs, and always-on common configuration.
- Lines 8412-8911 define CR3 `RAWLANE0` through `RAWLANE3`; each 125-entry raw lane window covers PCS transfer input/output, FSM calibration/adaptation/status registers, IRQ status/clear/mask controls, PMA transfer registers, TX/RX control registers, ATE overrides, and master-MPLL loop control.
- Lines 8912-9321 define CR3 `RAWAONLANE0` through `RAWAONLANE3` and `RAWAONLANEX`; each always-on lane window has an 82-entry pattern for AFE/CTLE/DFE calibration offsets, RX adaptation state, slicer controls, MPLL coarse tune/status, signal detect, vref/DCC calibration, firmware config, transceiver mode, RX signal-detect config, and TX DCC config.
- Lines 9322-9460 define CR3 `SUPX`, the generic or broadcast counterpart to the CR3 supervisor region at `0x8000-0x8096`.
- Lines 9461-9632 define the beginning of CR3 `LANEX`, the generic or broadcast counterpart to the addressed lane windows at `0x9000-0x90e0`.

## Control Flow

There is no runtime control flow. The file content in this range is static preprocessor data emitted in register-map order.

The only ordering semantics are structural:

1. Finish CR2 broadcast/support and generic-lane regions that began before this chunk.
2. Start a new CR3 indirect address block at line 7643.
3. Define CR3 concrete lane and raw lane instances before the `LANEX`/`RAWLANEX` generic forms.
4. Stop mid-CR3 generic-lane analog family at line 9632.

Runtime sequencing, polling, interrupt clearing, calibration ordering, and lock rules are all in consumers that include this header and in the matching field-mask definitions, not in this offset-only chunk.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, take locks, or emit code.

The constants indirectly affect hardware state when consumer code uses them with DPCS indirect read/write helpers. Incorrect offsets here could redirect writes or reads for:

- MPLL, SSC, refclk, bandgap, RTUNE, and analog override programming in CR2/CR3 supervisor regions.
- TX/RX lane power-state transitions, power-up timing, DCC controls, clock alignment, and LBERT/test controls.
- RX VCO/CDR calibration, DPLL bounds, adaptation, DFE taps, slicer levels, and status counters.
- Raw-lane PCS/PMA transfer interfaces, FSM fast-calibration controls, and IRQ status/clear/mask registers.
- Always-on lane signal detect, vref/DCC calibration, firmware state, and transceiver mode controls.
- Generic `SUPX`, `LANEX`, `RAWLANEX`, and `RAWAONLANEX` broadcast-style or lane-independent access paths that may affect more than one lane depending on consumer-side addressing rules.

Because the macros are offsets only, bit-level write semantics such as status-only fields, write-one-to-clear bits, reserved bits, and field widths must be resolved from the matching shift/mask header and hardware documentation.

## Dependencies

Visible and inferred dependencies:

- The file-level include guard, license, direct `regDPCSSYS_CR*_DPCSSYS_CR_ADDR/DATA` aliases, and earlier address blocks are outside this chunk but define the larger header context.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h` is the expected matching field shift/mask header for DPCS 4.2.2 registers. This chunk alone does not describe bit positions or masks.
- AMDGPU display and DPCS code depends on the `ixDPCSSYS_*` naming convention for indirect DPCS register access, typically paired with separate address/data register programming for the selected CR instance.
- SOC/display register helpers and ASIC-specific resource tables supply the physical base routing and instance selection. These `ix*` values are not enough to issue MMIO accesses without that surrounding access path.
- Adjacent DPCS revision headers, such as `dpcs_4_2_0_offset.h` and other `dpcs_*_offset.h` files, are related generated maps. Consumers must include the revision that matches the target ASIC.
- Hardware register database generation is an external source of truth. Local source inspection can describe names and patterns but cannot prove that a numeric offset is correct for silicon.

## Risks And Invariants

- Boundary risk: line 7246 starts in the middle of `CR2_SUPX_ANA_MPLLA_*`; `MPLLA_MISC`, `MPLLA_OVRD`, `MPLLA_ATB`, and `MPLLA_CTR1/2` are immediately before the chunk.
- Boundary risk: line 9632 is only the first CR3 `LANEX_ANA_*` register. The remaining `LANEX_ANA` RX/TX analog registers and CR3 `RAWLANEX` definitions follow after this chunk.
- The CR3 block is highly repetitive across `LANE0`-`LANE3`, `RAWLANE0`-`RAWLANE3`, and `RAWAONLANE0`-`RAWAONLANE3`. Generation mistakes are hard to spot because many names differ only by lane number and offsets mostly follow regular `0x100` strides.
- Lanes 0 and 3 expose smaller addressed-lane subsets than lanes 1 and 2 in this chunk. That asymmetry should not be normalized by hand without checking neighboring chunks and the generated register database.
- `SUP` versus `SUPX`, `LANE*` versus `LANEX`, `RAWLANE*` versus `RAWLANEX`, and `RAWAONLANE*` versus `RAWAONLANEX` are distinct namespaces with similar suffixes. Consumer code must choose addressed-instance or generic/broadcast forms deliberately.
- `RAW*`, `AON`, and `ANA` names imply low-level PHY and always-on hardware controls. Incorrect offsets can break link training, lane calibration, power sequencing, signal detection, or interrupt handling in ways that may be platform-specific and difficult to diagnose.
- Macro namespace is global after inclusion. Including incompatible DPCS revision offset headers in the same translation unit can create duplicate definitions or accidental use of offsets for the wrong hardware generation.
- Since there are no `_BASE_IDX` constants in this range, any tool expecting offset/base pairs must treat `ix*` indirect offsets differently from physical `reg*` or `mm*` register definitions.

## Unresolved Cross-Chunk References

- The CR2 address-block comment and the beginning of the CR2 register map are before this range.
- The first visible CR2 macro is not a family boundary; the earlier `CR2_SUPX_DIG` and `CR2_SUPX_ANA_MPLLA` entries determine the complete supervisor/broadcast context.
- The CR3 `regDPCSSYS_CR3_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR3_DPCSSYS_CR_DATA` direct access aliases appear near the top of the file, outside this chunk.
- The CR3 `LANEX_ANA` family continues after line 9632 with additional TX, RX, raw memory, and raw generic-lane definitions.
- The file-level closing `#endif` is outside this chunk.
- Field-level meanings and safe read/write sequences require the matching `dpcs_4_2_2_sh_mask.h` header, AMDGPU display/DPCS consumer code, and hardware documentation.
