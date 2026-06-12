# Chunk Research: chunk_0c4b9e03f952_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`
Line range: 9633-11957

## Scope

This chunk is the final slice of the generated AMD DPCS 4.2.2 register offset header. It contains preprocessor constants only: no functions, structs, enums, storage, or executable C statements. The public surface is a set of `#define` macros mapping generated register names to fixed hexadecimal register offsets or base-index values.

The range starts in the middle of the `ixDPCSSYS_CR3_*` indirect-register block, at `ixDPCSSYS_CR3_LANEX_ANA_TX_PWR_OVRD`. It then completes the `CR3` `LANEX_ANA`, `RAWMEM`, and `RAWLANEX_DIG` tail. Lines 9793-11940 contain the complete `// addressBlock: dpcssys_cr4_rdpcstxcrind` block, followed by the local `regRDPCSPIPE*_RDPCSPIPE_PHY_CNTL6` compatibility aliases and the closing `#endif` for the header.

## APIs And Data Defined

- Defines 2,314 macros in this line range: 158 `ixDPCSSYS_CR3_*` offsets, 2,146 `ixDPCSSYS_CR4_*` offsets, and 10 `regRDPCSPIPE*_RDPCSPIPE_PHY_CNTL6*` macros.
- The visible `CR3` tail covers:
  - `CR3_LANEX_ANA_*` analog TX/RX offsets from `0x90e1` through `0x90ff`, including TX power override, ATB/debug taps, TX DCC DAC/control, TX termination controls, RX clock/CDR/SLC/power/squelch/calibration, and RX ATB measurement controls.
  - `CR3_RAWMEM_DIG_ROM_CMN0_B0_R0` and `CR3_RAWMEM_DIG_RAM_CMN0_B0_R0` at `0xa000` and `0xc000`.
  - `CR3_RAWLANEX_DIG_*` offsets from `0xe000` through `0xe0c8`, covering raw lane PCS transfer registers, FSM timing/status, IRQ control and clear registers, PMA transfer registers, TX/RX control registers, and ATE/loopback-related PCS registers.
- The `CR4` address block begins at line 9793 and declares offsets for the `dpcssys_cr4_rdpcstxcrind` indirect register space with base address `0x0`.
- `CR4_SUP_DIG_*` and `CR4_SUP_ANA_*` cover supervisor/common controls at low offsets, including ID code, reference clock overrides, MPLLA/MPLLB divider/HDMI/SSC/charge-pump overrides, ASIC inputs, bandgap, prescaler, RTUNE, MPLL control/status/power timing, SSC generator, clock/reset timing, and analog override/status outputs.
- `CR4_LANE0_*` through `CR4_LANE3_*` define per-lane digital and analog offsets. Lane 1 and lane 2 include the full digital and TX/RX analog register sets; this chunk's lane 0 and lane 3 sections include the digital set and only the TX analog tail visible for those lanes. These groups cover ASIC lane/TX/RX override inputs and outputs, TX power-state and DCC controls, RX stats/matchers, MPHY controls, digital-to-analog override outputs, analog TX controls, and, where present, analog RX controls.
- `CR4_RAWCMN_DIG_*` defines raw common digital offsets for common control, MPLLA/MPLLB override and bandwidth/SSC controls, extended lane FSM operation, MPLL state, TX calibration code, SRAM init status, OCLA, supervisor analog override, PCS/FW ID codes, AON RTUNE values for RX/TXDN/TXUP indexes 0-7, power/resource overrides, VREF status, reference range override, and miscellaneous common configuration.
- `CR4_RAWLANE0_DIG_*` through `CR4_RAWLANE5_DIG_*` define repeated raw-lane register windows at `0x3000`, `0x3100`, `0x3200`, `0x3300`, `0x3400`, and `0x3500`. Each raw lane exposes PCS TX/RX override/input/output registers, RX adaptation acknowledgement/FOM, TX cursor direction registers, lane number, ATE overrides, RX equalization and phase-2 calibration controls, FSM timing/status, IRQ status/clear/mask registers, PMA transfer registers, TX/RX control and OCLA/status registers, and ATE/master-MPLL/loopback-related PCS offsets.
- `CR4_RAWAONLANE0_DIG_*` through `CR4_RAWAONLANE5_DIG_*` define always-on raw-lane offsets around `0x5000`-`0x5551`, including RX/TX RTUNE set/stat fields, RX/TX DCC calibration code, RX adaptation power-on, adaptive monitor configuration, AFE/DFE IQ threshold and adaptation controls, RX/TX calibration scheduling/status, TX DCC configuration/status, TX power state controls, TX training/LBERT controls, TX/RX PMA/PCS status, and scope/status/debug controls.
- `CR4_RAWAONLANEX_DIG_*` defines the lane-X always-on aggregate window around `0x7000`-`0x7051`, mirroring the raw AON lane register families for indexed or broadcast-style access.
- `CR4_SUPX_DIG_*` and `CR4_SUPX_ANA_*` define supervisor-X common digital and analog windows at `0x8000`-`0x8096`, structurally matching the low `SUP` block but at the X-addressed range.
- `CR4_LANEX_DIG_*`, `CR4_LANEX_ANA_*`, `CR4_RAWMEM_*`, and `CR4_RAWLANEX_DIG_*` define indexed lane-X digital/analog, raw memory, and raw-lane-X offsets at `0x9000`-`0xe0c8`, mirroring the per-lane and raw-lane families for indirect indexed access.
- The final `regRDPCSPIPE*_RDPCSPIPE_PHY_CNTL6` macros map logical pipe instances 0, 2, and 4 to offset `0x2d73`, logical pipe instances 1 and 3 to `0x2e4b`, and set all five `_BASE_IDX` values to `2`.

## Control Flow

There is no runtime control flow in this chunk. The header is a compile-time hardware-register map.

The implicit external flow is:

1. AMDGPU/DC code includes this offset header for DPCS 4.2.2 ASIC support.
2. Register access helpers select a concrete DPCS instance, lane, raw lane, lane-X index, or RDPCSPIPE logical instance.
3. Code combines these offset macros with companion base-index macros, shift/mask headers, and MMIO/indirect-register accessors.
4. Hardware observes reads or writes to the selected DPCS register and changes PHY/link, PLL, lane, calibration, IRQ, status, or diagnostic state.

The ordering of macros in this chunk is generated map ordering, not an executable sequence. Similar families repeat across concrete lanes and lane-X aggregate windows, but call sites decide which address family to use.

## State And Data Effects

- The chunk itself mutates no software state and allocates no memory.
- The macros are ABI-like data for hardware programming. Any consumer write using these offsets can affect DPCS PHY state, including PLL configuration, link-lane power state, TX/RX overrides, analog tuning, DCC/RTUNE calibration, interrupt status, loopback/test behavior, and raw diagnostic registers.
- Offset values are dense within many register families but intentionally contain gaps. Examples include `SUP_DIG` gaps around low common controls and raw-lane windows that jump between PCS, FSM, IRQ, PMA, TX control, RX control, and ATE subranges.
- The `LANEX` and `RAWLANEX` names represent indexed or aggregate access patterns and should not be treated as simple aliases for a fixed concrete lane without checking the surrounding access path.
- The RDPCSPIPE tail intentionally aliases five logical pipe names onto two physical offsets, according to the visible comment that RDPCSPIPE has only two instances.

## Dependencies

- Depends on Linux AMDGPU/DC register access infrastructure that interprets `reg*`, `ix*`, and `_BASE_IDX` macros for direct or indirect register reads/writes.
- Depends on companion `dpcs_4_2_2_sh_mask.h` bitfield definitions for fields inside these offset registers. This offset file alone cannot describe bit positions, masks, legal values, reset values, or write semantics.
- Depends on generated AMD hardware register database conventions. Macro names encode the block, instance, sub-block, register name, and addressing style; call sites rely on the generated names remaining stable.
- Depends on the wider file for earlier address blocks and for the include guard opened before this range.
- Cross-version users may compare nearby DPCS 4.2.0 and 4.2.3 offset headers, but this chunk should remain authoritative for DPCS 4.2.2 unless the hardware database is regenerated.

## Risks And Invariants

- Manual edits are high risk. Wrong offsets compile cleanly but can silently target the wrong hardware register.
- The chunk starts mid-`CR3`; merged documentation must include earlier chunks to reconstruct the full `dpcssys_cr3_rdpcstxcrind` map.
- Per-lane repetition is intentional. Apparent duplicates across `LANE*`, `RAWLANE*`, `RAWAONLANE*`, `LANEX`, `RAWLANEX`, and `RAWAONLANEX` should not be deduplicated by hand because different access paths and address windows may be required by hardware.
- Reserved register names and undocumented gaps should remain untouched. Using reserved offsets or filling gaps from pattern inference can program undefined hardware space.
- Analog, PLL, DCC, RTUNE, EQ, termination, power-state, and calibration offsets are electrically sensitive. Bad consumers can break link training, power sequencing, calibration convergence, or signal integrity.
- IRQ status, clear, and mask offsets are behaviorally sensitive. Callers must know whether the underlying register uses write-one-to-clear, read-clear, mask-enable, or mask-disable semantics from the bitfield docs and hardware programming guide.
- The RDPCSPIPE alias hack is a known invariant and risk: logical pipes 2-4 reuse offsets for the only two physical instances. The visible TODO says this should be verified for DCN315, so downstream code should not assume this mapping is universally valid across future display IP revisions.
- The closing `#endif` is part of this line range. Any generated or manual edit above it must preserve the header guard structure.

## Unresolved Cross-Chunk References

- Lines before 9633 contain the beginning and most of the `CR3` block, including the missing `ixDPCSSYS_CR3_LANEX_ANA_TX_OVRD_MEAS` at `0x90e0` and all earlier `CR3` supervisor, concrete-lane, raw common, raw lane, raw AON, supervisor-X, and lane-X definitions.
- The include guard opening and file provenance comments are outside this chunk, so the exact guard macro name and generation metadata are resolved by earlier lines.
- Companion shift/mask definitions are outside this file. They are required to map these offsets to individual bitfields and to understand field widths, reserved bits, reset values, and access side effects.
- Driver call sites are outside this chunk. The exact programming sequences for PLL setup, lane power-up, link training, DCC calibration, RX adaptation, AON tuning, IRQ handling, loopback, and diagnostic reads must be resolved in AMDGPU/DC source files.
- The RDPCSPIPE TODO at lines 11943-11944 leaves an explicit cross-version validation question for DCN315 or related IP: whether two physical RDPCSPIPE instances still justify the logical 0/2/4 and 1/3 alias mapping in DPCS 4.2.2.
