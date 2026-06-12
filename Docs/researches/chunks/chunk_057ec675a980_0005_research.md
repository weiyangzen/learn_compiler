# Chunk Research: chunk_057ec675a980_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`
Line range: 9636-11973

## Scope

This chunk is the final large slice of the DPCS 4.2.0 register offset header. It is generated-style preprocessor data for AMD display PHY/DPCS register addressing. There are no functions, structs, enums, storage objects, or executable statements in this range.

The chunk contains 2,326 visible `#define` lines: 2,304 `ixDPCSSYS_*` indirect-register offset macros, 12 `RDPCSPIPE*_RDPCSPIPE_PHY_CNTL6` field shift/mask macros, and 10 `regRDPCSPIPE*_RDPCSPIPE_PHY_CNTL6` physical register aliases or `_BASE_IDX` values. It closes the file with `#endif` at line 11973.

## APIs And Data Defined

The main API exported by this range is a macro namespace of DPCS indirect register offsets:

- `ixDPCSSYS_CR3_*`: the tail of the CR3 `LANEX`, `RAWMEM`, and `RAWLANEX` address space.
- `ixDPCSSYS_CR4_*`: the full `dpcssys_cr4_rdpcstxcrind` address block beginning at line 9796 with base address `0x0`.
- `RDPCSPIPE{0,1}_RDPCSPIPE_PHY_CNTL6__*_{SHIFT,MASK}`: bit-field metadata for `RDPCS_PHY_DPALT_DP4`, `RDPCS_PHY_DPALT_DISABLE`, and `RDPCS_PHY_DPALT_DISABLE_ACK`.
- `regRDPCSPIPE{0..4}_RDPCSPIPE_PHY_CNTL6` and `_BASE_IDX`: physical-register offsets for `RDPCSPIPE_PHY_CNTL6`, with a local note that only two RDPCSPIPE instances really exist.

Major register families and ranges visible in this chunk:

- Lines 9636-9793 finish CR3 generic-lane analog and raw-lane tables: `CR3_LANEX_ANA_*` at `0x90e1-0x90ff`, `CR3_RAWMEM_*` at `0xa000/0xc000`, and `CR3_RAWLANEX_DIG_*` at `0xe000-0xe0c8`.
- Lines 9798-9936 define `CR4_SUP` supervisor/common registers at `0x0000-0x0096`, including ID code, refclk/MPLL overrides, SSC controls, ASIC inputs, analog bandgap/prescaler/RTUNE/MPLL controls, MPLL power control/status/timers/calibration, and analog override outputs.
- Lines 9937-10512 define `CR4_LANE0` through `CR4_LANE3` addressed lane windows at `0x1000-0x13ef`. Lanes 1 and 2 are complete through RX analog registers, while lanes 0 and 3 are smaller visible subsets focused on ASIC/TX/RX-stat/analog TX entries.
- Lines 10513-10564 define `CR4_RAWCMN_DIG_*` common raw registers at `0x2000-0x2040`, including common control, fast flags, clock status, MPLL disable, clock control, init-done flags, bandgap/RTUNE outputs, and AON common configuration.
- Lines 10565-11064 define `CR4_RAWLANE0` through `CR4_RAWLANE3` raw per-lane digital register windows. Each lane has the same 125-entry pattern at stride `0x100`, covering PCS transfer, FSM, IRQ control, PMA transfer, TX/RX control, ATE override, and master MPLL loop registers.
- Lines 11065-11474 define `CR4_RAWAONLANE0` through `CR4_RAWAONLANE3` and `CR4_RAWAONLANEX` always-on lane windows. Each 82-entry block covers AFE/CTLE/DFE calibration offsets, RX adaptation state, slicer control, MPLL coarse tune/status, signal detect, vref/DCC calibration, firmware config, transceiver mode, RX sigdet config, and TX DCC config.
- Lines 11475-11613 define `CR4_SUPX` at `0x8000-0x8096`, a generic or broadcast-style counterpart to `CR4_SUP`.
- Lines 11614-11816 define `CR4_LANEX` at `0x9000-0x90ff`, a generic or broadcast-style counterpart to the per-lane `CR4_LANE*` windows.
- Lines 11817-11943 define `CR4_RAWMEM` and `CR4_RAWLANEX`, with raw memory offsets at `0xa000/0xc000` and generic raw-lane digital offsets at `0xe000-0xe0c8`.

## Control Flow

There is no runtime control flow in this chunk. There are also no preprocessor conditionals inside the requested range except the final `#endif` closing the file-level include guard.

The ordering is register-map order: finish CR3, start and complete the CR4 address block, define per-lane and generic-lane windows, then append RDPCSPIPE field and physical-register aliases. Runtime sequencing, polling, and register write/read control flow live in the AMDGPU display/DPCS consumers that include this header.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, take locks, or mutate driver state.

The constants indirectly control hardware state when consumers use them with AMDGPU register access helpers. Wrong values in this range would redirect DPCS programming for MPLL/reference clock setup, TX/RX power and calibration, CDR/VCO control, RX adaptation and DFE state, interrupt status/clear/masking, signal detect, PMA/PCS transfer, raw memory access, always-on lane status, and DP alternate-mode PHY control.

The `RDPCSPIPE_PHY_CNTL6` field macros define three bits: `DPALT_DP4` at bit 16, `DPALT_DISABLE` at bit 17, and `DPALT_DISABLE_ACK` at bit 18. The register aliases map apparent pipes 0, 2, and 4 to offset `0x2d73`, and apparent pipes 1 and 3 to offset `0x2e4b`, all with base index `2`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h` is the matching shift/mask header for DPCS 4.2.0 register fields not defined in this offset chunk.
- AMDGPU display code and generated register access macros depend on the `ixDPCSSYS_*` naming convention to address indirect DPCS registers.
- SOC15 or display register helpers supply the actual base address routing for `regRDPCSPIPE*_RDPCSPIPE_PHY_CNTL6_BASE_IDX 2`; this header only provides offsets and base-index constants.
- Adjacent DPCS version headers, including `dpcs_4_2_2_offset.h` and `dpcs_4_2_3_offset.h`, are related generated register maps and may share consumer patterns while representing different hardware revisions.
- Hardware register database generation is an external dependency. Local source alone cannot prove that each offset matches silicon documentation.

## Risks And Invariants

- Boundary risk: the chunk starts mid-family with `CR3_LANEX_ANA_TX_PWR_OVRD` at line 9636. Earlier CR3 `LANEX` analog and raw-lane definitions are in prior chunks.
- Boundary risk: the file-level include guard start, license, and earlier address blocks are outside this range; only the closing `#endif` is visible at line 11973.
- The `CR4_LANE*`, `CR4_RAWLANE*`, `CR4_RAWAONLANE*`, `CR4_LANEX`, `CR4_RAWLANEX`, and `CR4_RAWAONLANEX` families are highly repetitive. Generation or copy errors are difficult to spot because offsets mostly differ by regular `0x100` or broadcast-window strides.
- Some addressed lane windows are not symmetrical in this chunk: lane 1 and lane 2 contain fuller RX power/VCO/CDR/adaptation/analog RX coverage, while lane 0 and lane 3 visible portions omit many corresponding entries. This may reflect generation data, hardware exposure, or chunk-boundary/file-context decisions and should not be normalized by hand.
- `CR4_SUP` and `CR4_SUPX` are near-duplicates at different address windows. Consumers must choose the correct instance or broadcast/generic form.
- The RDPCSPIPE section is explicitly marked as a hack because only two RDPCSPIPE instances exist, while aliases are provided for pipes 0 through 4. Code that assumes all five are independent could write the same two underlying registers repeatedly.
- `_SHIFT` and `_MASK` values for `RDPCSPIPE_PHY_CNTL6` must stay synchronized with the real register layout. These field macros live in an offset header rather than only in the matching sh/mask header, so duplicate-definition assumptions should be checked before adding new field metadata.
- Macro namespace is global after inclusion. Mixing incompatible ASIC-family DPCS offset headers in one translation unit risks duplicate macro definitions or accidental use of offsets for the wrong hardware revision.

## Unresolved Cross-Chunk References

- Earlier chunks contain the start of `dpcs_4_2_0_offset.h`, the include guard opening, and the earlier CR0-CR3 register blocks that contextualize the CR3 tail visible here.
- The first visible CR3 line is not a block boundary; the preceding `CR3_LANEX_ANA_*` definitions are before line 9636.
- Bit-level meanings for most `ixDPCSSYS_*` registers require the matching `dpcs_4_2_0_sh_mask.h` file and hardware documentation.
- Consumer-side access patterns, sequencing requirements, polling loops, and lock ordering are outside this header and must be resolved in AMDGPU display/DPCS driver code.
- The RDPCSPIPE alias hack likely depends on caller-side pipe-to-instance mapping rules that are not visible in this chunk.
