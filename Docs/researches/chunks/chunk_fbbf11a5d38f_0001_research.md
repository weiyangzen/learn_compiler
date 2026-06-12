# Chunk Research: chunk_fbbf11a5d38f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`
Line range: 1-2471

## Scope

This chunk is the opening slice of the generated DPCS 4.2.2 register-offset header. It contains the MIT license, opens the `_dpcs_4_2_2_OFFSET_HEADER` include guard, and defines preprocessor constants for DPCS display PHY/control registers. The range is data-only C preprocessor content: it has no functions, structs, enums, inline code, or runtime statements.

The visible address blocks start with direct MMIO-style `reg*` offsets for DPCSSYS CR address/data windows, panel power sequencing, RDPCSTX instances 0-4, DCIO common/chip GPIO, and UNIPHY reserved control ranges. At line 1193 the file switches to indirect `ix*` control-register offsets for `dpcssys_cr0_rdpcstxcrind`; the chunk then covers CR0 supervisor, lane, raw common, raw lane, IRQ, PMA/PCS, and the beginning of raw always-on lane registers. The chunk ends mid-block after `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_LIN`; the next raw AON lane offsets continue outside this requested range.

## APIs And Data Defined

- The exported API surface is a large set of generated macros. Lines 1-2471 contain 2,386 `#define` directives: 1 include-guard macro, 1,108 `reg*` symbols, 1,277 `ix*` symbols, and 554 `*_BASE_IDX` companion symbols.
- `reg<name>` macros define direct register offsets, while `reg<name>_BASE_IDX` selects the generated base segment used by token-pasting register-table macros. In this chunk all visible `*_BASE_IDX` values are `2`.
- `ix<name>` macros define indirect CR indexes, not direct MMIO addresses. They have no `*_BASE_IDX` companion in this range because consumers access them through CR address/data windows such as `regRDPCSTX0_RDPCS_TX_CR_ADDR` and `regRDPCSTX0_RDPCS_TX_CR_DATA`.
- The first five DPCSSYS CR address/data aliases map CR0-CR4 to the same offsets used by each RDPCSTX instance's `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA`.
- `PWRSEQ0` and `PWRSEQ1` define panel/backlight GPIO and timing registers: enable/control/mask/value registers, panel power-sequence control/state/delays/reference dividers, PWM control/period/lock, and spare registers.
- `RDPCSTX0` through `RDPCSTX4` each expose the same visible direct-register pattern: top-level control, clock, interrupt control, PLL update data/override address/data, CR address/data, SRAM control, scratch/spare, debug config, PHY control 0-17, PHY fuses, RX load value, DMCU DPALT control registers, DPALT control, and `RDPCS_CNTL3`.
- DCIO common/chip coverage includes generic control, DCIO/ref-clock control, UNIPHY A-E link and channel crossbar controls, write-command delay, pinstraps, intercept state, BL PWM frame-start display select, GSL genlock/swaplock pad controls, soft reset, GPIO masks/A/EN/Y for generic/DDC/HPD/genlock/power-sequence pins, pad strength, AUX control, TX/RX enable, and miscellaneous spare registers.
- UNIPHY instance ranges visible for `DCIO_UNIPHY1` through `DCIO_UNIPHY4` define sequential `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` offsets for each instance. These names are opaque generated placeholders; their semantics require the matching mask/header or hardware register database.
- CR0 indirect indexes begin with supervisor digital/analog MPLL, SSC, RTUNE, bandgap, power, calibration, and override/status registers. They then enumerate per-lane digital/analog register groups for lanes 0-3 and raw common/raw lane groups with PCS, FSM, IRQ, PMA, TX/RX control, and ATE-related offsets.

## Control Flow

There is no executable control flow in this chunk. It participates in control flow indirectly through macro expansion in AMD display resource setup:

1. `dcn315_resource.c` includes this header with `dpcs_4_2_2_sh_mask.h`.
2. Register-list macros such as `DPCS_DCN31_REG_LIST(id)` and `DCN3_1_RDPCSTX_REG_LIST(id)` token-paste instance names into `regRDPCSTX<id>_*` macros and their `*_BASE_IDX` partners.
3. Resource helper macros such as `SRI`, `SRII`, and `SR` add `BASE(reg..._BASE_IDX)` to the offset and populate register tables for link encoders and HPO DP link encoder state.
4. Runtime display code then uses those populated addresses with register read/write/update helpers.

The `ixDPCSSYS_CR0_*` values follow a different access path: software writes an indirect index through a CR address register and reads or writes data through the paired CR data register. The exact helper path is outside this chunk, but the visible address/data-window macros establish that contract.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes by itself.
- Its constants become compile-time inputs for hardware MMIO and indirect PHY/PCS register access.
- Hardware state reachable through visible direct `reg*` consumers includes panel/backlight power sequencing, DDC/AUX/HPD/power GPIOs, UNIPHY link/crossbar setup, DCIO clock/reset/pinstrap state, RDPCSTX clock/control/interrupt/debug state, DisplayPort lane PHY controls, PLL update plumbing, fuses, DPALT controls, and CR address/data windows.
- Hardware state represented by visible `ix*` indexes includes MPLL/SSC/RTUNE calibration, lane TX/RX override and status, RX adaptation/DFE/CTLE/VCO calibration, lane IRQ mask/clear/state, PCS/PMA transfer controls, FSM debug/status, ATE overrides, and the beginning of always-on lane calibration/status registers.
- Numeric offsets and base-index selectors are the key state contract. A wrong offset can still compile but direct later register operations to the wrong display PHY or support register.

## Dependencies

- Direct visible consumer: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.
- `dcn315_resource.c` defines `DPCS_BASE__INST0_SEG0` through `DPCS_BASE__INST0_SEG5` and matching `DCN_BASE__INST0_SEG*` values. Its generic `BASE()` macro expands through `DCN_BASE__INST0_SEG*`; for this platform the visible DCN and DPCS segment values match, so `BASE(2) + reg...` still resolves against the intended segment.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h` defines `DPCS_DCN31_REG_LIST(id)` and `DPCS_DCN31_MASK_SH_LIST(mask_sh)`, which consume visible `RDPCSTX` direct offsets and the matching field masks/shifts.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h` defines `DCN3_1_RDPCSTX_REG_LIST(id)`, which consumes `RDPCSTX_PHY_CNTL6` offsets for RDPCSTX instances 0-4.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`; this chunk only supplies offsets and base selectors, not bit shifts or masks.
- Neighbor DPCS offset headers for other ASIC revisions are comparison points, but this file is the DPCS 4.2.2 contract selected by DCN 3.1.5 resource setup.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Generated offsets, indexes, and instance numbering must not be hand-edited without hardware-register-source validation.
- Every visible direct `reg*` offset in this chunk, except the include-guard macro and `ix*` indirect indexes, is expected to remain paired with a visible `reg*_BASE_IDX` macro. Token-pasting consumers rely on exact names and suffixes.
- Duplicate numeric values are intentional in several places. CR address/data aliases share offsets with RDPCSTX CR address/data registers, and UNIPHY reserved ranges overlap RDPCSTX instance offsets because they are different generated symbolic views over related address windows.
- `ix*` values are not absolute MMIO offsets. Treating them like `reg*` direct offsets would target invalid addresses; they must be used with the corresponding CR address/data indirect access mechanism.
- Instance prefixes are semantically significant. Confusing `RDPCSTX0` through `RDPCSTX4`, `DCIO_UNIPHY1` through `DCIO_UNIPHY4`, CR0 lane numbers, raw lane numbers, or raw AON lane groups can compile while programming the wrong PHY lane or link block.
- The file is an incomplete header within this chunk: the include guard is opened here and the closing `#endif` is much later in the full file.
- The chunk terminates inside `dpcssys_cr0_rdpcstxcrind`, so validators must not assume the final visible CR0 raw-AON-lane group is complete.

## Unresolved Cross-Chunk References

- Lines after 2471 continue `ixDPCSSYS_CR0_RAWAONLANE0_*` starting with `DIG_RX_PHSADJ_MAP`, then the rest of CR0 raw AON lane and subsequent address blocks.
- Later chunks are needed to see CR1-CR4 indirect register maps, any additional DPCS/DPIO/DIG/HPO direct-offset regions, and the final include-guard close.
- Field meanings and legal values for all visible registers require `dpcs_4_2_2_sh_mask.h` and the consuming driver code; this offset chunk alone does not define bit-level semantics.
- The hardware register generator or source database that explains reserved UNIPHY names, CR-index gaps, duplicate offsets, and lane-layout asymmetries is not present in this chunk.
- Runtime sequences for panel power, link encoder setup, HPO DP link programming, PHY calibration, and indirect CR access are implemented outside this header; this chunk only supplies address/index constants.
