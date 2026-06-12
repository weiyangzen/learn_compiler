# Chunk Research: chunk_0bc4b4fc0a2b_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`
Line range: 13319-15846

## Scope

This chunk is a middle slice of the generated DCN 4.2.0 register-offset header. It contains only C preprocessor `#define` data for register offsets and matching `*_BASE_IDX` segment selectors; there are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the tail of `dce_dc_hpo_dp_dphy_sym320_dispdec`, then covers HPO DP stream/link/SYM32/DPHY blocks for instances 1, 2, and 3. It then moves into MPC composition and color-management registers: MPCC0-3 top-level composition controls, MPCC OGAM0-3 output gamma blocks, MPC output CSC/mux/debug registers, RMCM0-1 resampling/color-management blocks, DC_PERFMON22, and the beginning of MPCC_MCM0. The final line ends inside MPCC_MCM0 first gamut-remap coefficients.

## APIs And Data Defined

- The API surface is 2,392 visible `#define` lines: 1,196 offset macros and 1,196 `*_BASE_IDX` macros.
- Register offset macros use names such as `regDP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL`, `regDP_SYM32_ENC2_DP_SYM32_ENC_VID_MSA0`, `regMPCC0_MPCC_TOP_SEL`, `regMPCC_OGAM3_MPCC_OGAM_LUT_DATA`, and `regMPC_RMCM1_MPC_RMCM_3DLUT_DATA`.
- `*_BASE_IDX` macros select the base-address segment used by generated register access tables. In this chunk, HPO DP-related macros use base index `2`, while MPC/MPCC/DC_PERFMON color and composition macros use base index `3`.
- The first visible line is a boundary continuation: `regDP_DPHY_SYM320_DP_DPHY_SYM32_TP_PRBS_SEED0_BASE_IDX` pairs with an offset macro immediately before this range.
- The final visible line is also a boundary continuation: `regMPCC_MCM0_MPC_MCM_FIRST_GAMUT_REMAP_C23_C24_A` appears without its `BASE_IDX`, which follows after this range.

Major visible register groups:

- HPO DP stream encoder instances 1-3: clock control, input mux, audio control, clock ramp adjuster FIFO status/control, and spare registers.
- APG6-8, DME6-8, and VPG6-8 sideband packet blocks: audio packet generator controls, DME memory/control registers, VPG generic packet access/data, GSP update controls, status, memory power, and ISRC access/data.
- DP SYM32 encoder instances 1-3: video FIFO control, MSA and pixel-format double-buffering, MSA payload registers, HBLANK, SDP/GSP controls, audio SDP controls, metadata packet control, VBID/stream/panel replay, CRC, symbol counters, ALPM controls, SEC generic packet controls, debug, and spare registers.
- DP link encoder instances 1-3: clock control and spare registers.
- DP DPHY SYM32 instances 1-3 plus the tail of instance 0: link/control, clock validation, debug pattern, symbol error counters, VC payload/rate/SAT state, eDP ASSR and ALPM controls, test pattern seeds/custom values, error status, and symbol count controls.
- MPCC0-3 top-level composition blocks: top/bottom selection, alpha and pre-multiplied alpha controls, bias/gain, output selection, opacity, DWB muxing, status, and memory power controls.
- MPCC OGAM0-3 blocks: output gamma control, LUT index/data/read-write controls, RAMA/RAMB start/end/slope/base/offset/region tables, gamut remap control and coefficient registers.
- MPC OCSC block: output mux registers, denormalization controls, gamut remap matrix A/B controls, output CSC coefficient groups for OCSC0-3, output CSC mode, debug control/index/data, and test debug access.
- MPC RMCM0-1 blocks: shaper controls and LUTs, 3DLUT access/data/output normalization and offsets, 1DLUT controls and RAMA/RAMB tables, gamut remap matrices, output CSC controls, MCM/OGAM selection, clock gating, memory power, debug, and test debug registers.
- DC_PERFMON22: performance counter control/config/low/high/status registers for the MPC area.
- MPCC_MCM0 beginning: shaper, 3DLUT, 1DLUT RAMA/RAMB, and first gamut remap setup through part of matrix A.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time inputs to AMD display register-list construction.

The typical consuming flow is:

1. DCN 4.2 code includes `dcn_4_2_0_offset.h` with the matching `dcn_4_2_0_sh_mask.h`.
2. Register-list macros paste symbolic register names into `reg...` and `reg..._BASE_IDX` constants.
3. Hardware access helpers combine the offset with the selected base segment to form MMIO addresses.
4. Driver code uses those addresses to initialize or update HPO DP encoders, packet generation, MPC composition, color-management LUTs, CSC/gamut matrices, and performance counters.

Incorrect values in this chunk affect control flow indirectly by sending later MMIO reads/writes to the wrong register or base segment.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers of these constants affect display hardware state: DP stream/link/PHY programming, audio and generic sideband packet generation, video timing metadata, CRC/symbol counter state, ALPM/eDP behavior, MPC blending/composition state, output gamma LUTs, 1D/3D LUTs, gamut remap matrices, output CSC matrices, clock/memory power controls, debug selectors, and performance counter state.
- Offset/base-index pairs are inseparable data. The same numeric offset with a different base index can resolve to a different absolute MMIO address.
- Repeated instance families are intentionally regular. HPO DP instances 1-3 have parallel stream/APG/DME/VPG/SYM32/link/DPHY register shapes at different base addresses, and MPCC/OGAM/RMCM instances repeat similar color-management register layouts with instance-specific prefixes and offsets.

## Dependencies

- Direct include consumers visible in this repository include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`; this offset header does not define bit shifts or masks.
- Absolute address calculation depends on the generated AMD display base-address infrastructure used by register macros and MMIO helpers. This chunk supplies offsets and base indexes, not the base segment table itself.
- Semantic consumers are spread across DCN 4.2 display resource setup, IRQ/GPIO/clock code, DMUB support, HPO DP encoder/link/PHY paths, MPC/MPCC composition code, and color-management/LUT programming paths.

## Risks And Invariants

- Generated-register-map fidelity is the main invariant. A single changed numeric offset or base index can compile cleanly while programming the wrong hardware register.
- Macro names are part of the API. Token-pasting register-table code depends on exact prefixes, instance numbers, and suffixes.
- Offset macros and `*_BASE_IDX` macros must stay paired. This chunk has two boundary exceptions caused solely by the requested line range: one base index without its offset at the start and one offset without its base index at the end.
- Instance numbering is easy to confuse. HPO DP instance labels in this slice include stream/link/SYM32/DPHY instances 1-3, while APG/DME/VPG labels are 6-8 for those same visible stream-encoder groups.
- Base index transitions matter. DP/HPO blocks use base index `2`; MPC/MPCC/DC_PERFMON blocks use base index `3`. Cross-copying definitions between those domains would silently target the wrong segment.
- Repeated OGAM/RMCM/LUT table regions contain long, regular sequences. Mechanical validation should allow intentional gaps and repeated shapes while checking that RAMA/RAMB, color channel, region, and A/B matrix suffixes remain ordered and paired.
- Field-level behavior cannot be inferred safely from offsets alone. Names indicate likely hardware roles, but masks, shifts, access type, reset values, and sequencing requirements are outside this header.

## Unresolved Cross-Chunk References

- Lines before 13319 contain the beginning of `dce_dc_hpo_dp_dphy_sym320_dispdec`, including the missing `regDP_DPHY_SYM320_DP_DPHY_SYM32_TP_PRBS_SEED0` offset and earlier DPHY instance 0 controls.
- Lines after 15846 contain `regMPCC_MCM0_MPC_MCM_FIRST_GAMUT_REMAP_C23_C24_A_BASE_IDX`, the rest of MPCC_MCM0, later MCM instances if present, and the closing portion of the generated header.
- The matching `dcn_4_2_0_sh_mask.h` is required for bitfield-level interpretation of all registers listed here.
- Driver call sites that build and use DCN 4.2 register tables are outside this chunk, so this report cannot verify which listed registers are actively accessed on each ASIC/display path.
- The upstream generator or hardware register database is not present in this slice; gaps, reserved offsets, and exact access restrictions remain externally defined.
