# Chunk Research: chunk_c3dc8ed59f62_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`
Line range: 5188-7673

## Scope

This chunk is a generated-style AMD DCN 3.1.2 ASIC register-offset header slice. It contains preprocessor constants only: each hardware register is represented by a `#define reg... <offset>` macro plus a paired `#define reg..._BASE_IDX <segment-index>` macro. There are no functions, structs, enums, runtime branches, or direct side effects in this range.

The chunk begins mid-block at the tail of DPP2 DSCL register definitions, continues through DPP2 and DPP3 display pipe processor blocks, and then covers a large part of the MPC block. It ends at the first register of `MPC_RMU1`, so the RMU1 shaper and later file content are cross-chunk continuations.

## APIs And Exports

The exported API surface is the macro namespace consumed by AMD display code and register helper macros. Representative public macro families visible here include:

- `regDSCL2_*`: tail of DPP2 scaler, line buffer, output buffer, and DSCL memory power offsets.
- `regCM2_*` and `regCM3_*`: DPP2/DPP3 color management register offsets for post-CSC, gamut remap, biases, gamma correction LUTs, shaper LUTs, 3D LUTs, blend alpha, memory power, and test debug registers.
- `regDPP_TOP2_*` and `regDPP_TOP3_*`: DPP top-level control, soft reset, CRC, and host read control offsets.
- `regDC_PERFMON13_*`, `regDC_PERFMON14_*`, and `regDC_PERFMON15_*`: display performance counter and perfmon offsets for DPP2, DPP3, and MPC perfmon blocks.
- `regCNVC_CFG3_*` and `regCNVC_CUR3_*`: DPP3 converter configuration and cursor-related offsets.
- `regDSCL3_*`: DPP3 scaler, tap control, filter ratios/init values, viewport, overscan, recout, MPC size, line buffer, DSCL memory, and output buffer offsets.
- `regMPCC0_*` through `regMPCC3_*`: four MPCC instance offsets for top/bottom selection, OPP routing, MPCC control/state, update-lock selection, gains, background color, memory power, and status.
- `regMPC_*`, `regADR_*`, `regCFG_*`, and `regCUR_*`: MPC global control, reset, CRC, perfmon event control, bypass background, host read, pending status, vupdate lock sets, DWB mux, output CSC, and RMU registers.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*`: MPCC output gamma RAM A/B/LUT programming offsets for each of four MPCC output gamma instances.

The paired `_BASE_IDX` macros in this chunk are part of the public contract. Values are predominantly `2` for DPP display pipe blocks and `3` for MPC blocks. Consumers generally combine them with the corresponding offset macro, for example through local helper patterns equivalent to `BASE(regFOO_BASE_IDX) + regFOO`.

## Address Blocks

Visible address-block comments partition the macro stream:

- Lines 5188-5220: tail of the preceding DPP2 DSCL block; the block header is outside this chunk.
- Lines 5221-5724: `dce_dc_dpp2_dispdec_cm_dispdec`, base address `0xb58`, `regCM2_*`.
- Lines 5725-5740: `dce_dc_dpp2_dispdec_dpp_top_dispdec`, base address `0xb58`, `regDPP_TOP2_*`.
- Lines 5741-5762: `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, base address `0x43e8`, `regDC_PERFMON13_*`.
- Lines 5763-5828: `dce_dc_dpp3_dispdec_cnvc_cfg_dispdec`, base address `0x1104`, `regCNVC_CFG3_*`.
- Lines 5829-5840: `dce_dc_dpp3_dispdec_cnvc_cur_dispdec`, base address `0x1104`, `regCNVC_CUR3_*`.
- Lines 5841-5912: `dce_dc_dpp3_dispdec_dscl_dispdec`, base address `0x1104`, `regDSCL3_*`.
- Lines 5913-6416: `dce_dc_dpp3_dispdec_cm_dispdec`, base address `0x1104`, `regCM3_*`.
- Lines 6417-6432: `dce_dc_dpp3_dispdec_dpp_top_dispdec`, base address `0x1104`, `regDPP_TOP3_*`.
- Lines 6433-6454: `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, base address `0x4994`, `regDC_PERFMON14_*`.
- Lines 6455-6582: `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc3_dispdec`, instance base addresses `0x0`, `0x80`, `0x100`, and `0x180`, `regMPCC[0-3]_*`.
- Lines 6583-6654: `dce_dc_mpc_mpc_cfg_dispdec`, base address `0x0`, MPC global/control/update-lock offsets.
- Lines 6655-6676: `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, base address `0x1901c`, `regDC_PERFMON15_*`.
- Lines 6677-7396: `dce_dc_mpc_mpcc_ogam0_dispdec` through `dce_dc_mpc_mpcc_ogam3_dispdec`, base addresses `0x0`, `0x200`, `0x400`, and `0x600`, output gamma programming for four MPCC OGAM instances.
- Lines 7397-7538: `dce_dc_mpc_mpc_ocsc_dispdec`, base address `0x0`, MPC output mux, denorm clamp, and output CSC coefficient offsets.
- Lines 7539-7673: start of `dce_dc_mpc_mpc_rmu_dispdec`, base address `0x0`, RMU control and RMU0 shaper/3DLUT offsets, ending at `regMPC_RMU1_SHAPER_CONTROL`.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time macro expansion:

1. A consumer includes this header along with the matching DCN 3.1.2 shift/mask header.
2. Consumer-side register tables or access helpers reference a symbolic `reg...` name.
3. Preprocessor expansion supplies the register offset and the corresponding base-index macro.
4. Register helper code combines base segment and offset to address hardware registers.

The ordering in the file is meaningful as a hardware block map, not as executable order. Repeated instance families, such as MPCC0-3 and MPCC_OGAM0-3, expose a regular offset stride pattern that higher-level code may rely on indirectly through generated register lists.

## State

No C storage or runtime state is declared. The state represented here is hardware-address metadata:

- Register offsets such as `0x0ff6`, `0x1110`, `0x0500`, and `0x06b9`.
- Base index selectors, mostly `2` for DPP segments and `3` for MPC segments.
- Instance identity encoded in macro names, such as `CM2` versus `CM3`, `MPCC0` through `MPCC3`, and `MPCC_OGAM0` through `MPCC_OGAM3`.
- Hardware feature groupings encoded by prefixes: color management, conversion, scaler, perfmon, multipipe composition, output gamma, output CSC, and RMU shaper/3DLUT.

Since these macros are constants, any wrong value becomes a runtime hardware access bug in consumers rather than a local failure in this header.

## Dependencies

This chunk depends on the broader generated register-header convention used by AMD GPU display code:

- It is included directly by DCN31 resource, IRQ, and DMUB code alongside `yellow_carp_offset.h` and `dcn/dcn_3_1_2_sh_mask.h`.
- It must match the shift/mask definitions in `dcn_3_1_2_sh_mask.h`; offsets alone are insufficient for field-level access.
- It depends on consumer helper macros such as `BASE(...)`, `REG_OFFSET_EXP(...)`, register table initializers, and low-level read/write wrappers to interpret `_BASE_IDX` values.
- It is parallel to neighboring ASIC offset headers for other DCN revisions, so shared macro names like `regCM2_CM_CONTROL`, `regMPCC0_MPCC_CONTROL`, and `regMPC_OUT0_CSC_MODE` may have revision-specific offsets.

No standard-library or kernel APIs are used directly in this range.

## Risks

- Offset/base-index mismatch risk: each register macro must stay paired with the correct `_BASE_IDX`; a wrong base index can redirect access to the wrong MMIO segment even if the offset value looks valid.
- Revision drift risk: this file shares many macro names with other DCN offset headers, but offsets differ across revisions. Accidentally including the wrong ASIC header can compile cleanly and fail only as incorrect hardware programming.
- Chunk-boundary risk: line 5188 starts after the DPP2 DSCL block header and line 7673 ends after only the first RMU1 macro. A merged report must join surrounding chunks before describing full DSCL2 or RMU1 coverage.
- Generated-file maintenance risk: manual edits to individual offsets can break regular instance stride patterns for MPCC, OGAM, OCSC, or RMU blocks.
- Testability risk: compile tests only validate macro existence. Functional validation requires register access paths or hardware/ASIC-specific tests that exercise display color, scaler, composition, perfmon, and RMU programming.

## Unresolved Cross-Chunk References

- The address-block header for the `regDSCL2_*` tail at lines 5188-5220 is above this chunk, along with earlier DSCL2 scaler definitions.
- Any file-level include guards, license text, generator comments, and earlier DCN 3.1.2 register blocks are outside this chunk.
- The `dce_dc_mpc_mpc_rmu_dispdec` block continues after line 7673 with `MPC_RMU1` shaper/LUT/3DLUT definitions and likely additional RMU instances or related registers.
- Field definitions for these offsets live in the matching `dcn_3_1_2_sh_mask.h` file and are not visible in this chunk.
- The actual register-list initializers that decide which of these macros are used for DPP, MPC, MPCC, OCSC, OGAM, and RMU programming are in AMD display source files outside this header.
