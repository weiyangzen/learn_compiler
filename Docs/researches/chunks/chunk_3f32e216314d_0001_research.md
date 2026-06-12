# Chunk Research: chunk_3f32e216314d_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`
Line range: 1-2458

## Scope

This chunk is the opening slice of the generated AMD MMHUB 1.7 register-offset header. It contains the AMD MIT-style license, opens the `_mmhub_1_7_OFFSET_HEADER` include guard, and defines C preprocessor constants for early MMHUB register offsets plus their `*_BASE_IDX` segment selectors.

The range is data-only preprocessor content. It contains no functions, structs, enums, executable statements, or local storage. The visible address blocks are six DAGB decoder blocks and the first two MMEA address-decoder blocks:

- `mmhub_dagb_dagbdec0`, base address comment `0x68000`, macros `regDAGB0_*`, offsets `0x0000` through `0x007f`.
- `mmhub_dagb_dagbdec1`, base address comment `0x68200`, macros `regDAGB1_*`, offsets `0x0080` through `0x00ff`.
- `mmhub_dagb_dagbdec2`, base address comment `0x68400`, macros `regDAGB2_*`, offsets `0x0100` through `0x017f`.
- `mmhub_dagb_dagbdec3`, base address comment `0x68600`, macros `regDAGB3_*`, offsets `0x0180` through `0x01ff`.
- `mmhub_dagb_dagbdec4`, base address comment `0x68800`, macros `regDAGB4_*`, offsets `0x0200` through `0x027f`.
- `mmhub_dagb_dagbdec5`, base address comment `0x68a00`, macros `regDAGB5_*`, offsets `0x0280` through `0x02ff`.
- `mmhub_ea_mmeadec0`, base address comment `0x68c00`, macros `regMMEA0_*`, offsets beginning at `0x0300`.
- `mmhub_ea_mmeadec1`, base address comment `0x69100`, macros `regMMEA1_*`, offsets beginning at `0x0440`; the requested chunk ends inside this block.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `reg<MMHUB_REGISTER>` and `reg<MMHUB_REGISTER>_BASE_IDX`.
- Offset constants hold register indices used by AMDGPU SOC15 register access macros. Examples visible in this chunk include `regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE 0x005e`, `regDAGB1_CNTL_MISC2 0x00ea`, `regDAGB5_PERFCOUNTER_RSLT_CNTL 0x02fa`, `regMMEA0_ADDRDEC_SELECT 0x0413`, and `regMMEA1_EDC_CNT3 0x0554`.
- Every visible `*_BASE_IDX` macro in lines 1-2458 has value `0`. The base-index value selects the MMHUB segment table entry when consumers build an absolute MMIO address.
- The chunk contains 2,401 register-related macro definitions: 1,201 offset macros and 1,200 `*_BASE_IDX` macros. The one-pair difference is caused by the line-range boundary: `regMMEA1_EDC_CNT3` appears at line 2458 and its `regMMEA1_EDC_CNT3_BASE_IDX` partner is on the next line outside the chunk.
- The include guard contributes one additional non-register `#define`, `_mmhub_1_7_OFFSET_HEADER`.

The DAGB instance shape is highly regular. Each visible `regDAGB<N>_*` block defines read-client routing/status registers (`RDCLI0` through `RDCLI15`, pending states, TLB/OARB/OSD signals), read path controls (`RD_CNTL`, `RD_GMI_CNTL`, address/output burst and lazy timers, VC controls, TLB and return-credit controls), write-client routing/status registers (`WRCLI0` through `WRCLI15`, pending states, DBUS pending states), write path controls (`WR_CNTL`, `WR_GMI_CNTL`, address/data burst and lazy timers, VC controls, TLB/data/misc credits, OSD and atomic FIFO credits), GPU snoop override registers, fatal-error control/status registers, FIFO/credit status, performance counters, an L1TLB register read/write window, and reserve slots.

The MMEA blocks define memory/address-decoder and arbitration registers. Visible `regMMEA0_*` and `regMMEA1_*` families include DRAM/GMI/IO client-to-group mapping, group-to-VC mapping, lazy and CAM controls, page/group burst controls, priority age/queuing/fixed/urgency and quantum registers, urgency masking, address normalization base/limit/offset and mega-base/mega-limit registers, DRAM/GMI hole and non-power-of-two channel controls, address-decoder bank/misc/harvest controls, address-decoder chip-select base/mask/config/selector/column/rank-map tables for decoders 0-2, global normalization controls, SDP arbitration/priority/credit/reserve registers, latency sampling, performance counters, EDC counters and mode, DSM controls, clock-gating control, error status, `MISC`/`MISC2`, and `ADDRDEC_SELECT`.

## Control Flow

There is no runtime control flow in this chunk. The control-flow impact is indirect: C files include this header and pass the symbolic offsets to SOC15 register access helpers.

The typical consumer flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes `mmhub/mmhub_1_7_offset.h` and the matching `mmhub/mmhub_1_7_sh_mask.h`.
2. Code reads or writes registers through macros such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_SOC15_OFFSET`, `WREG32_SOC15_OFFSET`, and `SOC15_REG_OFFSET`.
3. For repeated instances, consumer code may calculate a register stride from two generated offsets. In `mmhub_v1_7_init_snoop_override_regs`, the DAGB stride is computed as `regDAGB1_WRCLI_GPU_SNOOP_OVERRIDE - regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and then used as an offset multiplier for multiple DAGB instances.
4. Field-setting and mask macros from the paired sh/mask header are applied to values read from these offsets before writing them back.

Because this header is compile-time data, a wrong macro value changes later driver behavior by redirecting an MMIO access, not by changing local branch structure.

## State And Data Effects

- This chunk has no mutable C state and performs no reads or writes by itself.
- Its constants describe hardware register state that consumers may read or modify during MMHUB initialization, clock-gating management, memory hub setup, error handling, performance monitoring, snoop override setup, and address-decoder programming.
- DAGB registers affect request routing and pending status for MMHUB read/write clients, virtual channel controls, TLB/data/return credits, snoop override behavior, fatal-error reporting, FIFO fullness/emptiness, and performance counter configuration.
- MMEA registers affect DRAM/GMI/IO request grouping, virtual channel selection, arbitration priority, urgency masking, address normalization, address decode layout, chip-select/rank/column selection, SDP arbitration and credits, EDC/DSM status, and clock/error controls.
- The repeated DAGB blocks encode instance state through offset stride. Consumers that derive instance addresses from `DAGB1 - DAGB0` depend on these offsets staying regularly spaced.
- The paired offset/`*_BASE_IDX` macros are part of the address calculation contract. In this chunk, the segment selector is uniformly `0`, but consumers still require the individual `*_BASE_IDX` names for generated access patterns and token-pasting compatibility.

## Dependencies

- Direct in-tree consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this header and the paired `mmhub_1_7_sh_mask.h`.
- Matching field definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`; this offset header does not define bit shifts, masks, or field semantics.
- Register access depends on AMDGPU SOC15 helper macros such as `RREG32_SOC15`, `WREG32_SOC15`, offset variants, and `SOC15_REG_OFFSET`.
- The MMHUB base address and segment mapping are not defined in this chunk. The `*_BASE_IDX` values are only useful when combined with SOC15 IP base data for the active ASIC instance.
- Related generated MMHUB headers, such as `mmhub_1_0_offset.h` and later MMHUB version headers, provide similar but not interchangeable register maps. The visible `mmhub_1_7` offsets are an ASIC contract and should not be inferred from another version.

## Risks And Invariants

- Exact register-map fidelity is the main invariant. Changing one offset or base index can compile successfully while causing the driver to read or write the wrong MMHUB register.
- Macro names are API. Consumers use symbolic names directly, and some generated access patterns require the exact `reg...` plus `reg..._BASE_IDX` pair.
- Offset/`*_BASE_IDX` pairs must remain adjacent and complete across the whole file. This chunk alone appears to have one unmatched offset only because the requested line range ends at `regMMEA1_EDC_CNT3`.
- DAGB instance spacing is consumed as data. `mmhub_v1_7.c` computes a distance between `regDAGB1_WRCLI_GPU_SNOOP_OVERRIDE` and `regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE`; disturbing the regular DAGB block layout would break multi-instance programming.
- Reserved offsets and visible gaps in the MMEA ranges should not be compacted. Gaps such as the missing offset between `ADDRNORM_MEGALIMIT_ADDR1` and `ADDRNORMDRAM_HOLE_CNTL`, and later jumps to harvest/global/mega-control ranges, reflect the hardware map.
- Duplicate register-family shapes across instances are intentional. A review tool should compare both name prefix and numeric offset stride instead of flagging repeated suffixes as duplication.
- Since every visible base index is `0`, a bulk edit could accidentally look harmless while changing the SOC15 segment selector for many registers. Base-index constants need the same generated-source discipline as offsets.
- The include guard is opened here but not closed within the chunk, so lines 1-2458 are not a standalone compilable header fragment.

## Unresolved Cross-Chunk References

- The `regMMEA1_EDC_CNT3_BASE_IDX` line, `regMMEA1_MISC_AON`, the `mmhub_ea_mmeadec2` block, later MMHUB register blocks, and the closing `#endif` are outside this chunk.
- The paired `mmhub_1_7_sh_mask.h` field masks are outside this chunk; bit-level meanings for `CNTL_MISC2`, snoop override fields, address decoder fields, EDC/DSM fields, and priority controls cannot be verified from offsets alone.
- Absolute MMIO addresses require SOC15/MMHUB base-table definitions and active instance selection, neither of which is present in this offset header.
- Runtime policy for which visible registers are touched is determined by `mmhub_v1_7.c` and related AMDGPU initialization, VM, clock-gating, SR-IOV, and fault-handling code outside this chunk.
- The generator or authoritative hardware register database for MMHUB 1.7 is not visible here, so the reason for reserved ranges, gaps, and block-specific omissions remains external.
