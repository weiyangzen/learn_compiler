# Chunk Research: chunk_c5552db70fa7_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`
Line range: 9647-11969

## Scope

This chunk is the final slice of the generated AMD DPCS 4.2.3 register offset header. It contains preprocessor data only: 2,316 visible `#define` register-offset macros plus the `dpcssys_cr4_rdpcstxcrind` address-block comments and the file-closing `#endif`. There are no functions, structs, enums, storage definitions, or executable C statements in this range.

The range starts inside the tail of the `CR3` generic lane-X register space, not at a source or hardware block boundary. It then starts and completes the full `CR4` indirect register block (`// addressBlock: dpcssys_cr4_rdpcstxcrind`, base address `0x0`) and closes the include guard at the end of the file.

## APIs And Data Defined

The public API exported by this chunk is the generated macro namespace of DPCS indirect register offsets:

- `ixDPCSSYS_CR3_LANEX_DIG_*` and `ixDPCSSYS_CR3_LANEX_ANA_*` at lines 9647-9693 finish the visible CR3 generic lane-X analog/digital tail. The registers cover RX analog IQ phase/sense/calibration controls, analog status and override outputs, TX DCC/override outputs, analog TX power/ATB/DCC/termination controls, and analog RX clock/CDR/SLC/power/squelch/calibration/ATB measurement controls.
- `ixDPCSSYS_CR3_RAWLANEX_DIG_*` at lines 9694-9818 covers the CR3 raw generic lane-X window from `0xe000` through `0xe0c8`. It includes PCS transfer override/input/output registers, RX adaptation acknowledgement/FOM and equalization controls, phase-2 calibration, FSM timing/status registers, IRQ status/clear/mask registers, PMA transfer registers, TX/RX control/status/OCLA registers, and ATE/master-MPLL related PCS registers.
- The `CR4` address block begins at lines 9821-9823 with `dpcssys_cr4_rdpcstxcrind`, base address `0x0`, and `ixDPCSSYS_CR4_SUP_DIG_IDCODE_LO`.
- `ixDPCSSYS_CR4_SUP_DIG_*` and `ixDPCSSYS_CR4_SUP_ANA_*` at lines 9823-9961 define low common/supervisor offsets from `0x0000` through `0x0096`. These cover ID code, refclk and MPLLA/MPLLB divider/HDMI/SSC/charge-pump overrides, supervisor and level overrides, ASIC input mirrors, bandgap/prescaler/RTUNE analog controls, MPLL analog control/status/timer/calibration registers, SSC generator controls, clock/reset power-up timers, RTUNE configuration/status, and analog override/status outputs.
- `ixDPCSSYS_CR4_LANE0_*` through `ixDPCSSYS_CR4_LANE3_*` at lines 9962-10537 define concrete lane windows from `0x1000` through `0x13ef`. Lanes 1 and 2 are the fullest visible lane windows, including digital ASIC TX/RX overrides, TX power/DCC/lane test controls, RX power/VCO/CDR/adaptation controls, RX stat/match counters, MPHY controls, digital-to-analog override outputs, analog TX controls, and analog RX controls. Lane 0 and lane 3 visible definitions are smaller subsets focused on digital ASIC/TX/RX-stat/TX-analog groups.
- `ixDPCSSYS_CR4_RAWCMN_DIG_*` at lines 10538-10589 defines the raw common digital window at `0x2000-0x2040`. It covers common control, MPLLA/MPLLB overrides and SSC controls, extended lane FSM operation, MPLL state, TX calibration code, SRAM init status, OCLA, supervisor analog override, PCS/FW ID codes, AON common RTUNE values for indexes 0-7, AON power/resource overrides, VREF status, reference range override, and common miscellaneous config.
- `ixDPCSSYS_CR4_RAWLANE0_DIG_*` through `ixDPCSSYS_CR4_RAWLANE3_DIG_*` at lines 10590-11089 define four repeated raw concrete-lane digital windows. Each 125-entry block uses a `0x100` stride from `0x3000` to `0x3300` and mirrors the same PCS transfer, FSM, IRQ, PMA, TX control, RX control, ATE, and master-MPLL register pattern.
- `ixDPCSSYS_CR4_RAWAONLANE0_DIG_*` through `ixDPCSSYS_CR4_RAWAONLANE3_DIG_*` at lines 11090-11417 define four always-on raw lane windows. Each 82-entry block covers RX/TX RTUNE and DCC calibration values, RX adaptation and monitor controls, AFE/DFE/IQ offsets, slicer controls, RX/TX calibration scheduling/status, TX DCC and power-state controls, TX training/LBERT controls, PMA/PCS status, scope/status/debug controls, MPLL bandgap control, signal detect controls, firmware configuration, transceiver mode, RX sigdet config, and TX DCC config.
- `ixDPCSSYS_CR4_RAWAONLANEX_DIG_*` at lines 11418-11499 provides the generic or indexed always-on lane-X counterpart at `0x7000-0x7051`.
- `ixDPCSSYS_CR4_SUPX_DIG_*` and `ixDPCSSYS_CR4_SUPX_ANA_*` at lines 11500-11638 define the supervisor-X/common-X window at `0x8000-0x8096`, structurally matching the low `SUP` block at a higher indexed or aggregate address range.
- `ixDPCSSYS_CR4_LANEX_DIG_*` and `ixDPCSSYS_CR4_LANEX_ANA_*` at lines 11639-11841 define the generic lane-X digital and analog window at `0x9000-0x90ff`, mirroring the concrete lane register families for indexed or broadcast-style access.
- `ixDPCSSYS_CR4_RAWLANEX_DIG_*` at lines 11842-11966 defines the CR4 raw generic lane-X window at `0xe000-0xe0c8`, mirroring the concrete raw-lane PCS/FSM/IRQ/PMA/TX/RX/ATE pattern.

Unlike nearby DPCS offset headers in this repository, this requested DPCS 4.2.3 chunk has no visible `CR3_RAWMEM`, `CR4_RAWMEM`, or local `RDPCSPIPE*_RDPCSPIPE_PHY_CNTL6` definitions in lines 9647-11969. The RDPCSPIPE and RDPCSTX physical-register aliases for this file appear earlier, outside the requested range.

## Control Flow

There is no runtime control flow. The only preprocessor control-flow artifact in the requested range is the final `#endif` at line 11969, which closes the file-level include guard opened before this chunk.

The implicit external flow is generated-register-map usage:

1. AMDGPU/DC code includes this offset header for DPCS 4.2.3 hardware support.
2. Driver register helpers select a DPCS CR instance, concrete lane, lane-X indexed/broadcast window, raw lane, raw AON lane, or common/supervisor window.
3. Consumers combine these `ixDPCSSYS_*` offsets with matching shift/mask macros and MMIO or indirect-register access helpers.
4. Hardware observes reads or writes to the selected DPCS register and changes PHY, PLL, lane, calibration, interrupt, test, or diagnostic state.

The order of macros follows hardware register-map order. It is not a programming sequence and does not imply that callers should write the registers in this order.

## State And Data Effects

This chunk directly mutates no software or hardware state. It does not allocate memory, take locks, perform I/O, or access registers by itself.

The macros are still state-critical data. A consumer write through these offsets may affect DPCS link and PHY behavior, including MPLL/reference clock setup, SSC, RTUNE, bandgap and prescaler control, TX power states, TX DCC and termination controls, RX CDR/VCO/power/adaptation, DFE/AFE/CTLE/slicer tuning, signal detect, IRQ status/clear/mask behavior, PMA/PCS transfer paths, loopback/test modes, firmware calibration knobs, OCLA/debug capture, and AON lane state.

The `LANEX`, `RAWLANEX`, `RAWAONLANEX`, and `SUPX` names indicate generic, indexed, or aggregate access paths. They should not be treated as simple aliases for a single concrete lane or supervisor window unless the surrounding access helper establishes that mapping.

## Dependencies

- The chunk depends on Linux AMDGPU/DC register access infrastructure that understands generated `ix*` offset macros and routes them through the correct indirect DPCS instance.
- Bit-level interpretation depends on the companion DPCS 4.2.3 shift/mask header, expected to be `dpcs_4_2_3_sh_mask.h`, plus hardware programming documentation. This offset header alone does not define bit positions, masks, legal values, reset values, read/write side effects, or write-one-to-clear behavior.
- The register names and offsets depend on AMD's generated hardware register database conventions. Manual changes can compile but still silently target the wrong silicon register.
- The chunk depends on earlier file content for the license, include guard opening, initial direct register aliases, RDPCSPIPE/RDPCSTX aliases, and earlier CR0-CR3 indirect register blocks.
- Cross-version comparison may use adjacent DPCS 4.2.x offset headers, but this file is the local authority for the 4.2.3 map in this source tree.

## Risks And Invariants

- The range begins mid-CR3. Earlier CR3 supervisor, lane, raw common, raw lane, raw AON, supervisor-X, and lane-X definitions are outside the chunk, so merged documentation must not infer full CR3 coverage from this slice alone.
- The range ends at EOF and includes the closing `#endif`. Any edit near the end of this file must preserve the include guard structure.
- Offsets are ABI-like hardware constants. Incorrect values or swapped macro names would compile cleanly but could misprogram PLLs, analog PHY controls, lane power sequencing, interrupt clear/mask state, or diagnostic/test paths.
- Repetition across `LANE*`, `RAWLANE*`, `RAWAONLANE*`, `LANEX`, `RAWLANEX`, `RAWAONLANEX`, `SUP`, and `SUPX` is intentional. The repeated families use different address windows and access semantics and should not be deduplicated by hand.
- Lane symmetry is not uniform in this chunk. Lane 1 and lane 2 expose full RX control/adaptation/analog RX sets in the visible range, while lane 0 and lane 3 visible sections are smaller. This may reflect hardware exposure or generated database choices and should not be normalized by pattern inference.
- Raw-lane and raw-AON-lane windows contain many status, calibration, IRQ, and override registers. Callers must know access semantics from the shift/mask and hardware docs before polling, clearing, or forcing fields.
- Reserved registers and gaps are part of the generated map. Filling gaps or programming reserved offsets from pattern guesses risks undefined hardware behavior.
- There are four concrete `CR4_RAWLANE*` and `CR4_RAWAONLANE*` windows visible here, not six. Consumers or documentation should not assume lane 4/5 existence for this DPCS 4.2.3 block based on other version headers.
- No `RAWMEM` offsets are visible in this chunk. If firmware or diagnostic code expects raw ROM/RAM windows, their presence or absence must be resolved elsewhere rather than inferred from adjacent versions.

## Unresolved Cross-Chunk References

- The include guard opening, file provenance comments, direct `regRDPCSTX*`/`regRDPCSPIPE*` aliases, and early display/DPCS address blocks are before line 9647.
- The missing beginning of the `CR3` `dpcssys_cr3_rdpcstxcrind` block is in earlier chunks; this range only shows the CR3 tail from `CR3_LANEX_DIG_ANA_RX_ANA_IQ_PHASE_ADJUST` onward.
- Most register field meanings require the matching `dpcs_4_2_3_sh_mask.h` file and hardware documentation.
- Driver-side sequencing for PLL setup, link training, lane power-up/down, RX adaptation, DCC/RTUNE calibration, signal detect handling, IRQ handling, loopback/test, and OCLA/debug capture is outside this header.
- The exact runtime meaning of `LANEX`, `RAWLANEX`, `RAWAONLANEX`, and `SUPX` depends on the indirect-register access path used by callers, which is not visible in this generated offset chunk.
