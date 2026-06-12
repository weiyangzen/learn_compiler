# Chunk Research: chunk_fad3f21720ce_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 5194-7670

## Scope

This chunk is a macro-only slice of the generated DCN 3.6.0 register offset header. It defines C preprocessor constants for hardware register offsets and their `_BASE_IDX` selectors; it contains no functions, types, structs, enums, storage, or executable statements.

The visible range starts with the final two macros for `DC_PERFMON14_PERFMON_LOW`, then covers MPC/MPCC register blocks for four MPCC instances, MPC configuration/perfmon/output color-space conversion, four repeated MPCC OGAM blocks, four repeated MPCC MCM blocks, two complete ABM instances, and the first offset macro of ABM2.

## APIs And Data Defined

- The public API surface is a set of `#define` constants. Each register normally appears as `reg<NAME>` for the register offset and `reg<NAME>_BASE_IDX` for the address base index.
- `regDC_PERFMON14_PERFMON_LOW` is a partial carry-in from the preceding DC perfmon block and uses base index `2`.
- `regMPCC0_*` through `regMPCC3_*` define the basic MPCC plane-composition controls for four instances: top/bottom input selection, OPP selection, MPCC control/state-machine control, update-lock selection, top/bottom gains, movable color-management location, background color components, memory power control, and status.
- `regMPC_*`, `regADR_*`, `regCFG_*`, and `regCUR_*` in the MPC configuration block define global MPC clock/reset/CRC/perfmon controls, bypass background colors, host-read/pending status, four sets of vertical-update lock registers, CRC results, and `MPC_DWB0_MUX`.
- `regDC_PERFMON15_*` defines a complete perfmon counter/control/status/readback block for the MPC perfmon address block.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*` define four repeated output-gamma/gamut-remap blocks. Each instance exposes OGAM control and LUT index/data/control registers, RAMA/RAMB start/slope/base/end/offset/region registers for RGB channels, and gamut-remap coefficient format, mode, and matrix coefficient registers.
- `regMPCC_MCM0_*` through `regMPCC_MCM3_*` define four repeated MPCC MCM blocks. Each instance exposes shaper control/offset/scale/LUT registers, shaper RAMA/RAMB region definitions, 3D LUT control/index/data/read-write/output-normalization registers, 1D LUT control/LUT/RAMA/RAMB definitions, and MCM memory power control.
- `regMPC_OUT0_*` through `regMPC_OUT3_*` define MPC output mux, denormalization control/clamp, output CSC coefficient format, CSC modes, and A/B matrix coefficient registers for four outputs.
- `regABM0_*` and `regABM1_*` define two complete adaptive backlight management blocks: BL1 PWM ambient/user/target/current/final/minimum duty controls, ABM control and lock registers, ACE slope/threshold/misc controls, histogram/luma statistic controls and status, 24 histogram result registers, and backlight master lock.
- The chunk ends immediately after `regABM2_BL1_PWM_AMBIENT_LIGHT_LEVEL`; the matching `_BASE_IDX` and the rest of ABM2 are outside this chunk.

## Control Flow

There is no C control flow in this range. Inclusion of the header only makes symbolic register offsets available to code compiled later.

The implied runtime control flow belongs to driver consumers that combine these offsets with AMDGPU/DC register access helpers. Those consumers can program MPCC composition routing, MPC update locks and CRC/perfmon collection, OGAM and MCM LUT loading, output CSC programming, and ABM/PWM backlight behavior by reading or writing the corresponding MMIO registers.

Several register families imply multi-step programming sequences outside this chunk:

- LUT programming uses index/data/control style registers for OGAM, MCM shaper, MCM 1D LUT, and MCM 3D LUT paths.
- Matrix programming uses coefficient-format/mode registers followed by coefficient register writes.
- Update-lock registers group address, configuration, and cursor vertical-update synchronization for sets 0-3.
- ABM programming combines PWM duty targets, ACE parameters, luma/histogram collection controls, histogram readback registers, and lock registers.

## State And Data Effects

- The chunk itself has no mutable C state and no side effects beyond defining macros during preprocessing.
- The macros describe mutable display hardware state. Writes through these offsets can alter MPCC layer selection/blending, OPP routing, background color, MPC reset/clock/CRC/perfmon state, output muxing, denormalization clamps, CSC matrices, gamma/gamut LUT contents, 3D/1D LUT contents, MCM/MPCC memory power, and ABM/PWM backlight policy.
- Status/readback-like registers include MPCC status, MPC pending status, CRC results, perfmon counter values, MCM/OGAM LUT read data paths, ABM current/final duty values, luma statistics, histogram results, and histogram/luma read progress.
- Most visible `_BASE_IDX` values are `3`, tying these offsets to the DC display register base used by the generated register access tables. The only visible exception in this chunk is the incoming `DC_PERFMON14_PERFMON_LOW_BASE_IDX`, which is `2` and belongs to a previous address block.

## Dependencies

- This header is guarded by the include guard opened earlier in the file and depends on consumers including it in C translation units or other generated register headers.
- It is normally paired with DCN 3.6.0 shift/mask headers that define bitfields for these register names. This offset header alone gives register addresses, not field layout.
- Consumers depend on AMDGPU/DC register accessor infrastructure that interprets `reg...` and `reg..._BASE_IDX` macros when building register lists or issuing MMIO reads/writes.
- The address-block comments are generated metadata and document hardware grouping: `dce_dc_mpc_*` for MPC/MPCC/OGAM/MCM/OCSC blocks and `dce_dc_opp_abm*` for output-pipe ABM blocks.
- Repeated instance blocks depend on strict offset spacing: MPCC basic blocks are repeated for instances 0-3, OGAM instances have separate base addresses `0x0`, `0x178`, `0x2f0`, `0x468`, MCM instances use `0x0`, `0x240`, `0x480`, `0x6c0`, and ABM instances begin at `0x0`, `0x104`, and `0x208`.

## Risks And Invariants

- Macro names are the ABI for generated and hand-written driver code. Renaming, removing, or changing capitalization will break consumers even though this file has no executable logic.
- Offset and base-index pairs must stay aligned. A correct offset with the wrong `_BASE_IDX`, or the reverse, can direct MMIO access to the wrong register aperture.
- The chunk has partial boundaries. `DC_PERFMON14` is incomplete at the start, and `ABM2` begins at the final line without its base-index macro or following register family.
- Repeated instance families are easy to corrupt with copy/paste mistakes. Instance suffixes, address increments, and register-order consistency across MPCC0-3, OGAM0-3, MCM0-3, MPC_OUT0-3, and ABM0-1 are important invariants.
- LUT, CSC, gamma, gamut, and ABM registers are often programmed in ordered sequences. This chunk does not encode ordering or locking rules, so consumers must preserve sequencing required by the display hardware.
- Memory power control macros (`MPCC*_MPCC_MEM_PWR_CTRL`, `MPCC_MCM*_MPCC_MCM_MEM_PWR_CTRL`) and reset/clock macros (`MPC_CLOCK_CONTROL`, `MPC_SOFT_RESET`) are high-impact: incorrect writes can disable blocks used by active display pipes.
- Register gaps are intentional. The visible offsets are not always contiguous, so code must use the generated constants rather than deriving addresses by arithmetic unless the hardware block explicitly supports it.

## Unresolved Cross-Chunk References

- The full `DC_PERFMON14` block is before line 5194; only `PERFMON_LOW` is visible here.
- The full ABM2 block starts at line 7668 and continues after line 7670; this chunk only includes its address-block comment, base address comment, and first register offset.
- Bitfield masks/shifts for every register are in companion `*_sh_mask.h` files and are not visible in this offset-only chunk.
- Actual call sites that use these offsets to program DCN 3.6.0 hardware are outside this file range.
- Hardware sequencing requirements for update locks, LUT loads, CSC updates, perfmon reads, memory power transitions, and ABM histogram/backlight operations must be resolved from surrounding driver code or AMD register specifications.
