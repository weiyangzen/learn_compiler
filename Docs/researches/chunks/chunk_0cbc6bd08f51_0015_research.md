# Chunk Research: chunk_0cbc6bd08f51_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 35052-37358

## Scope

This chunk is a generated AMD GPU register bitfield header segment. It contains only C preprocessor definitions for `__SHIFT` and `_MASK` constants; there are no functions, structs, enums, executable statements, or local includes in this line range.

The chunk begins in the middle of the `RLC_RLCS_POWER_BRAKE_CNTL` register definition, continues through several RLC/RLCS general, idle, power, auxiliary, bootload, and interrupt status fields, marks the end of the RLC/RLCS decode region, then starts the `gc_pwrdec` address block. Most of the range is a large repeated CGTS/CGTT clock-gating and power-decode mask table for shader arrays, quads, WGPs, CUs, SIMD/SQ, LDS, TA/TD, and TCP units.

## APIs And Constants

The exported API is the macro namespace consumed by AMDGPU register access code. Each hardware register field is represented as either:

- `<REGISTER>__<FIELD>__SHIFT`, giving the low bit position.
- `<REGISTER>__<FIELD>_MASK`, giving the already-positioned mask value.

The RLC/RLCS portion includes:

- Tail mask definitions for `RLC_RLCS_POWER_BRAKE_CNTL`: `POWER_BRAKE`, `INT_CLEAR`, `MAX_HYSTERESIS`, `HYSTERESIS_CNT`, and `RESERVED`.
- Six full-width general data registers, `RLC_RLCS_GENERAL_0` through `RLC_RLCS_GENERAL_5`, each exposing `DATA` at shift `0x0` with mask `0xFFFFFFFFL`.
- `RLC_RLCS_GRBM_IDLE_BUSY_STAT`, with idle/busy state and change bits for GRBM/RLC GC status and SDMA0/SDMA1.
- `RLC_RLCS_GRBM_IDLE_BUSY_INT_CNTL`, with SDMA busy interrupt clear bits.
- `RLC_RLCS_CMP_IDLE_CNTL` and `RLC_RLCS_POWER_BRAKE_CNTL_TH1`, both carrying interrupt clear, status/enable, max hysteresis, hysteresis count, and reserved fields.
- `RLC_RLCS_AUXILIARY_REG_1` through `_4`, each defining an 18-bit `ADDR` field and upper reserved bits.
- Single-bit controls for `RLC_RLCS_SPM_SQTT_MODE`, `RLC_RLCS_CP_DMA_SRCID_OVER`, and `RLC_RLCS_MP1_RLC_DOORBELL_CTRL`.
- `RLC_RLCS_UTCL2_CNTL`, including `MTYPE_NO_PTE_MODE`, GPA/VF override enables, GPA/VF override values, and reserved bits.
- `RLC_RLCS_BOOTLOAD_ID_STATUS1` and `RLC_RLCS_BOOTLOAD_ID_STATUS2`, mapping bootload IDs 0-31 and 32-63 to one bit each.
- `RLC_RLCS_EDC_INT_CNTL`, with `EDC_EVENT_INT_CLEAR`.

The `gc_pwrdec` portion starts at line 35305 and includes:

- Four quad-level state-machine control registers: `CGTS_SA0_QUAD0_SM_CTRL_REG`, `CGTS_SA0_QUAD1_SM_CTRL_REG`, `CGTS_SA1_QUAD0_SM_CTRL_REG`, and `CGTS_SA1_QUAD1_SM_CTRL_REG`. They share fields for sequence delays, mask/base/mode controls, override and light-sleep override, MGCG enable, clock-enable mode, software clock-enable, and clock-enable delay.
- Four quad monitor-delay registers, one per SA/quad combination, with `OFF_MONITOR_DELAY` and `ON_MONITOR_DELAY`.
- CGTS readback/control registers: `CGTS_RD_CTRL_REG` selects row/register muxes and `CGTS_RD_REG` exposes full-width `READ_DATA`.
- TCC disable masks for `CGTS_TCC_DISABLE` and `CGTS_USER_TCC_DISABLE`, each split into `HI_TCC_DISABLE` and `TCC_DISABLE`.
- `CGTS_STATUS_REG`, exposing MGCG enabled bits and 2-bit clock-gating status fields for SA0/SA1 quad0/quad1.
- `CGTT_SPI_CGTSSM_CLK_CTRL`, exposing group override bits `GRP3_OVERRIDE` through `GRP0_OVERRIDE`.
- Repeated WGP/CU control registers for `SA0` and `SA1`, WGP groups `00`, `01`, `02`, `10`, and `11`, CUs `CU0` and `CU1`, and subregisters `SIMD0_CTRL_REG`, `SIMD1_CTRL_REG`, `TATD_CTRL_REG`, and `TCP_CTRL_REG`.

The repeated WGP/CU register patterns are consistent:

- `SIMD0_CTRL_REG` covers `SIMD0` and `SQ0` fields. For `CU0` instances it also includes `SQC` fields; for `CU1` instances in this chunk it only includes `SIMD0` and `SQ0`.
- `SIMD1_CTRL_REG` covers `SIMD1` and `SQ1` fields. For `CU0` instances it also includes `LDS` fields; for `CU1` instances in this chunk it only includes `SIMD1` and `SQ1`.
- `TATD_CTRL_REG` covers `TA` and `TD`.
- `TCP_CTRL_REG` covers `TCPF` and `TCPI`.
- Each unit field has a value nibble plus override, busy override, light-sleep override, and SIMD-busy override masks where applicable.

The final visible register, `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG`, begins at line 37350 but is incomplete in this chunk; only its first eight shift definitions are present.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants that other C code can combine with register read/write helpers.

The only structural flow is the order of generated definitions:

1. Complete the tail of `RLC_RLCS_POWER_BRAKE_CNTL`.
2. Define RLC/RLCS general, status, interrupt, power, auxiliary, bootload, and EDC bitfields.
3. End the RLC/RLCS decode section via the `//RLC_RLCS_DEC_END` marker.
4. Enter `// addressBlock: gc_pwrdec`.
5. Define quad-level CGTS controls, status/readback controls, and SPI clock override fields.
6. Emit repeated per-SA/per-WGP/per-CU control-register bitfields.
7. Stop mid-register at the start of the next WGP block.

## State

This header does not allocate or mutate C state. Its effective state is the set of macro bindings visible after preprocessing. Those bindings are global within any translation unit that includes this header, subject to normal include-order and macro-redefinition rules.

The hardware state represented by the macros is register state outside the source file. The names indicate controls and statuses for:

- RLC/RLCS idle, interrupt-clear, power-brake, bootload-ID-loaded, auxiliary-address, SQTT mode, CP DMA source-ID override, UTCL2 override, MP1 doorbell, and EDC interrupt behavior.
- CGTS/CGTT clock-gating and power-decode controls across shader arrays/quads/WGPs/CUs.
- Per-unit override and busy/light-sleep/SIMD-busy override fields for SIMD, SQ, SQC, LDS, TA, TD, TCPF, and TCPI blocks.

## Dependencies

The definitions depend on adjacent generated AMD register headers for the corresponding register offsets and related constants. In this ASIC register family, `_sh_mask.h` files typically pair with headers that define register addresses and base indices; this chunk only supplies field shifts and masks.

Downstream users must know:

- Which register address macro pairs with each field macro.
- Whether the register is read-only, write-only, write-one-to-clear, or read/write.
- Whether reserved masks must be preserved across writes.
- Which ASIC/IP version and harvesting configuration make each WGP/CU/SA register valid.

The macro values also depend on the hardware spec or generation script that produced this file. No validation logic is present in the header itself.

## Risks And Edge Cases

- The chunk starts at mask definitions for `RLC_RLCS_POWER_BRAKE_CNTL`; its `__SHIFT` definitions are in a preceding chunk. Consumers need both pieces from the full header.
- The chunk ends after `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG__SQ0_BUSY_OVERRIDE__SHIFT`; the masks and remaining fields for that register continue later.
- Reserved-field masks are exposed as normal macros. Code that writes full register values must avoid unintentionally changing reserved bits unless the hardware programming model explicitly allows it.
- Several fields are named `*_INT_CLEAR`; these may be write-one-to-clear or otherwise side-effectful in hardware. The header only gives bit positions and masks, not access semantics.
- Bootload ID status fields define one bit per ID across two 32-bit registers. Off-by-one mistakes are easy when translating between ID numbers and `STATUS1`/`STATUS2`.
- The CGTS per-WGP tables are highly repetitive. A copy/paste or generation error in one instance would be hard to detect by inspection, and downstream code may assume regularity across SA/WGP/CU coordinates.
- Some visible topology is partial: this range covers WGP groups `00`, `01`, `02`, `10`, and `11` for both SAs, then starts `SA0_WGP12`. The full set of valid WGPs is not determinable from this chunk alone.
- Masks use `L` suffixes and values up to `0xFFFFFFFFL`. On normal Linux kernel targets this is expected, but external parsers should treat them as unsigned 32-bit register masks rather than signed arithmetic constants.

## Unresolved Cross-Chunk References

- The `RLC_RLCS_POWER_BRAKE_CNTL` shift definitions precede line 35052.
- Register address definitions for all RLC/RLCS and CGTS/CGTT registers are outside this `_sh_mask.h` line range, likely in a paired offset header.
- Accessor code that uses these masks, such as AMDGPU RLC, clock-gating, power-management, debug, or register dump paths, is outside this chunk.
- The meaning of RLC, RLCS, GRBM, SDMA, UTCL2, MP1, CGTS, CGTT, MGCG, WGP, CU, SIMD, SQ, SQC, LDS, TATD, TCP, TCC, and related hardware acronyms is not defined in this header segment.
- The complete `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG` definition continues after line 37358.
