# Chunk Research: chunk_34a59f415495_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`
Line range: 2486-4872

## Scope

This chunk covers a generated AMD DPCS 4.2.3 register-offset header segment. It contains 2,383 preprocessor constants and no executable C functions, types, structs, macros with parameters, or conditional logic. The constants expose indirect DPCS register offsets under the `ixDPCSSYS_...` naming family for portions of `CR0` and `CR1`.

The slice starts in the tail of a `CR0_RAWLANE3` raw-lane block and ends in the middle of `CR1_RAWAONLANE2`. Only the `CR1` address-block comment is present inside this range (`dpcssys_cr1_rdpcstxcrind`, base address `0x0`); surrounding address-block context for the preceding `CR0` entries and following `CR1` entries is outside this chunk.

## API Surface

The API exported by this chunk is a large set of compile-time numeric constants used by AMD display driver code to address DPCS hardware registers through indirect register access helpers. The public surface is entirely the macro names and their literal offset values.

Major groups in this chunk:

| Lines | Prefix | Count | Offset span | Notes |
| --- | --- | ---: | --- | --- |
| 2486-2497 | `ixDPCSSYS_CR0_RAWLANE3_*` | 12 | `0x33a3`-`0x33c8` | Tail of the CR0 raw lane 3 PCS/RX-control block inherited from the previous chunk. |
| 2498-2579 | `ixDPCSSYS_CR0_RAWAONLANE0_*` | 82 | `0x4000`-`0x4051` | Complete always-on raw lane 0 block for RX adaptation, DFE, signal detect, DCC, firmware config, and TX DCC config. |
| 2580-2661 | `ixDPCSSYS_CR0_RAWAONLANE1_*` | 82 | `0x4100`-`0x4151` | Complete always-on raw lane 1 block with the same register layout as lane 0 plus `0x100` lane stride. |
| 2662-2743 | `ixDPCSSYS_CR0_RAWAONLANE2_*` | 82 | `0x4200`-`0x4251` | Complete always-on raw lane 2 block with the same AON layout. |
| 2744-2825 | `ixDPCSSYS_CR0_RAWAONLANE3_*` | 82 | `0x4300`-`0x4351` | Complete always-on raw lane 3 block with the same AON layout. |
| 2826-2907 | `ixDPCSSYS_CR0_RAWAONLANEX_*` | 82 | `0x7000`-`0x7051` | Broadcast or lane-indexed AON lane-X aliases for the same register set. |
| 2908-3046 | `ixDPCSSYS_CR0_SUPX_*` | 139 | `0x8000`-`0x8096` | CR0 supervisor-X/common PLL, prescaler, level, calibration, and analog override/status offsets. |
| 3047-3249 | `ixDPCSSYS_CR0_LANEX_*` | 203 | `0x9000`-`0x90ff` | CR0 lane-X digital/analog lane, TX, RX, CDR, PCS, power, DCC, and reserved offsets. |
| 3250-3374 | `ixDPCSSYS_CR0_RAWLANEX_*` | 125 | `0xe000`-`0xe0c8` | CR0 raw lane-X PCS, FSM, RX control, ATE, and override offsets. |
| 3379-3517 | `ixDPCSSYS_CR1_SUP_*` | 139 | `0x0000`-`0x0096` | Start of the CR1 indirect address block; mirrors the supervisor/common register layout without the CR0 `X` suffix. |
| 3518-3602 | `ixDPCSSYS_CR1_LANE0_*` | 85 | `0x1000`-`0x10ef` | CR1 lane 0 digital/TX analog offsets; shorter than lane 1/2 because the RX analog tail is absent here. |
| 3603-3805 | `ixDPCSSYS_CR1_LANE1_*` | 203 | `0x1100`-`0x11ff` | Full CR1 lane 1 digital, TX, RX, CDR, PCS, power, DCC, and analog offsets. |
| 3806-4008 | `ixDPCSSYS_CR1_LANE2_*` | 203 | `0x1200`-`0x12ff` | Full CR1 lane 2 block with the same register layout as lane 1 plus `0x100` lane stride. |
| 4009-4093 | `ixDPCSSYS_CR1_LANE3_*` | 85 | `0x1300`-`0x13ef` | CR1 lane 3 digital/TX analog offsets; shorter like lane 0. |
| 4094-4145 | `ixDPCSSYS_CR1_RAWCMN_*` | 52 | `0x2000`-`0x2040` | CR1 raw common PLL, common control, SRAM, firmware ID, AON tuning, power-gating, VREF, and reference range offsets. |
| 4146-4270 | `ixDPCSSYS_CR1_RAWLANE0_*` | 125 | `0x3000`-`0x30c8` | Complete CR1 raw lane 0 PCS/FSM/RX-control/ATE block. |
| 4271-4395 | `ixDPCSSYS_CR1_RAWLANE1_*` | 125 | `0x3100`-`0x31c8` | Complete CR1 raw lane 1 block. |
| 4396-4520 | `ixDPCSSYS_CR1_RAWLANE2_*` | 125 | `0x3200`-`0x32c8` | Complete CR1 raw lane 2 block. |
| 4521-4645 | `ixDPCSSYS_CR1_RAWLANE3_*` | 125 | `0x3300`-`0x33c8` | Complete CR1 raw lane 3 block. |
| 4646-4727 | `ixDPCSSYS_CR1_RAWAONLANE0_*` | 82 | `0x4000`-`0x4051` | Complete CR1 always-on raw lane 0 block. |
| 4728-4809 | `ixDPCSSYS_CR1_RAWAONLANE1_*` | 82 | `0x4100`-`0x4151` | Complete CR1 always-on raw lane 1 block. |
| 4810-4872 | `ixDPCSSYS_CR1_RAWAONLANE2_*` | 63 | `0x4200`-`0x423e` | Partial CR1 always-on raw lane 2 block; remaining entries continue after this chunk. |

## Control Flow

There is no runtime control flow in this chunk. Inclusion of this header makes the constants available to C compilation units after the file-level include guard has admitted the header.

The practical access flow is external: AMD display code includes this offset header, combines these `ixDPCSSYS_*` offsets with matching shift/mask definitions and register-access helpers, and performs indirect reads or writes through the DPCS CR address/data registers defined earlier in the full file. Within this chunk, the only ordering semantics are generated table order and repeated address strides.

## State and Layout Invariants

The chunk mutates no C state. Its important state is the hardware address map encoded in macro names and literal values.

Key layout invariants visible here:

- CR0 AON lane offsets use lane-local base ranges `0x4000`, `0x4100`, `0x4200`, and `0x4300`, with a lane-X alias range at `0x7000`.
- CR1 lane blocks use lane base ranges `0x1000`, `0x1100`, `0x1200`, and `0x1300`. Lanes 1 and 2 expose full `0x..ff` RX/TX analog coverage, while lanes 0 and 3 stop at TX analog reserved offsets ending at `0x..ef`.
- CR1 raw lane blocks use base ranges `0x3000` through `0x3300`, each ending at PCS/ATE offset `0x..c8`.
- CR1 AON lane blocks mirror the CR0 AON lane-local layout beginning at `0x4000`, `0x4100`, and partially `0x4200` in this chunk.
- Common and supervisor blocks provide PLL, prescaler, spread-spectrum, calibration, OCLA, firmware, and analog override/status offsets separate from per-lane blocks.

## Dependencies

- The file-level include guard, copyright/license header, and initial direct register definitions are outside this chunk but govern how this chunk is consumed.
- Consumers depend on AMD display register-access infrastructure in the DRM AMDGPU/DC codebase. In this tree, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes `dpcs/dpcs_4_2_3_offset.h`.
- These offsets are normally paired with the corresponding bitfield header `dpcs_4_2_3_sh_mask.h`, which defines masks and shifts for the registers named here.
- Neighboring generated versions (`dpcs_4_2_0_offset.h`, `dpcs_4_2_2_offset.h`, `dpcs_3_1_4_offset.h`, and related DPCS headers) provide comparable register maps for other ASIC revisions. Compatibility decisions are made by including the revision-specific header, not by logic in this chunk.
- The chunk relies on the C preprocessor. No compiler symbols, structs, or functions are declared here beyond object-like macros.

## Risks and Edge Cases

- Because this is a hardware register map, incorrect literal values or names can silently route driver reads/writes to the wrong DPCS register. The most important risk is generated-data drift from the ASIC specification rather than local C logic.
- The chunk begins and ends mid-block. A reviewer looking only at these lines cannot verify full block completeness for `CR0_RAWLANE3` or `CR1_RAWAONLANE2`.
- Repeated lane blocks are highly regular, so copy-generation errors can be hard to spot. The visible strides are mostly consistent, but the intentional shorter CR1 lane 0/3 blocks must not be normalized blindly to match lane 1/2.
- `RAWLANEX`, `SUPX`, and `LANEX` names likely represent lane-X or broadcast/indexed access patterns. Callers must use them only where the surrounding DPCS access path expects that alias range.
- These macros have no namespace isolation beyond their long names. Collisions are avoided by generated naming conventions and the file include guard.
- There is no type safety: all offsets are plain integer constants, so misuse with the wrong register block, ASIC revision, or shift/mask header is compile-time invisible.

## Unresolved Cross-Chunk References

- Lines before 2486 contain the start of the `CR0_RAWLANE3` block and the active CR0 address-block comment. This chunk only sees the final 12 offsets for that block.
- Lines after 4872 contain the remainder of `CR1_RAWAONLANE2`, likely followed by `CR1_RAWAONLANE3`, lane-X aliases, and later CR blocks. Completeness of the CR1 AON lane map cannot be confirmed from this chunk alone.
- Earlier file lines define direct `regDPCSSYS_CR*_DPCSSYS_CR_ADDR`, `regDPCSSYS_CR*_DPCSSYS_CR_DATA`, and `_BASE_IDX` constants used to perform the indirect accesses that these `ixDPCSSYS_*` offsets target.
- The corresponding `dpcs_4_2_3_sh_mask.h` bitfield definitions are not in this chunk, so bit-level semantics for each offset remain external.
- Actual call sites and access helper behavior are outside this generated header. This report identifies the compile-time API but cannot prove which offsets are actively used by runtime code.
