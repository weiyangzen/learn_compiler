# Chunk Research: chunk_a839d12a82f4_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`
Line range: 2654-5164

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 register offset header. It contains preprocessor `#define` constants for AMD display hardware register offsets and their `*_BASE_IDX` selectors. There are no functions, structs, typedefs, includes, conditionals, or executable statements in the requested range.

The range is not a standalone logical section. It starts inside the `HUBPREQ1` address block whose block comment and earlier address registers are above line 2654, and it ends inside the `CM2` color-module gamma-correction register list with the matching `_BASE_IDX` for the final visible register on line 5165, outside this chunk.

An in-range count found 2,395 `#define` lines: 1,198 register offset macros and 1,197 `*_BASE_IDX` macros. The off-by-one is caused by the chunk ending after `regCM2_CM_GAMCOR_RAMB_REGION_10_11` but before `regCM2_CM_GAMCOR_RAMB_REGION_10_11_BASE_IDX`.

## APIs And Data Defined

The chunk exports compile-time register-address symbols named `reg...` plus companion `reg..._BASE_IDX` symbols. Consumers use these as hardware ABI constants rather than callable APIs. Each register macro gives a register offset such as `0x07bf`, while the base-index macro selects the `DCE_BASE.instance[0].segment[...]` entry used to form the final MMIO address.

Visible hardware blocks include:

- Tail of `HUBPREQ1`: flip interrupt, surface in-use/earliest-in-use, TTU QoS, VM aperture/TLB, blanking, prefetch, vblank, flip, nominal, delivery, cursor, destination delta, and memory power status/control registers.
- `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON8`: read-line/interrupt/status registers, cursor surface/position/DMDATA registers, and perf counter registers for HUBP instance 1.
- Full `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON9` groups.
- Full `HUBP3`, `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON10` groups.
- DPP instance 0 blocks: `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`, `DPP_TOP0`, and `DC_PERFMON11`.
- DPP instance 1 blocks: `CNVC_CFG1`, `CNVC_CUR1`, `DSCL1`, `CM1`, `DPP_TOP1`, and `DC_PERFMON12`.
- DPP instance 2 begins with `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, and the first part of `CM2`; the `CM2` block continues after this chunk.

The offset values are monotonically grouped by generated address-block order, but there are intentional gaps. Examples include skipped offsets between surface flip control and flip interrupt, VM aperture and TLB, memory-power controls and later vblank/flip parameter registers, and block-to-block padding.

## Control Flow

There is no runtime control flow in this chunk. Its behavior is entirely through C preprocessing: macro names are substituted into register-list initializers and MMIO helper expressions in other source files.

The operational control flow is external. In DCN315 resource setup, `dcn315_resource.c` includes this header and `dcn_3_1_5_sh_mask.h`, then builds register tables such as `dpp_regs[]` from `DPP_REG_LIST_DCN30(id)` and `hubp_regs[]` from `HUBP_REG_LIST_DCN30(id)`. Runtime driver code later reads or writes the selected registers through helpers such as `dm_read_reg_soc15`, `dm_write_reg_soc15`, `generic_reg_update_soc15`, and `generic_reg_set_soc15`.

## State And Data Effects

This chunk declares no mutable C state and performs no I/O. The only direct effect is compile-time symbol availability.

The indirect hardware state effects are significant: when a consumer references these macros, they determine which MMIO register is accessed for surface addresses, tiling/viewport state, HUBP request scheduling, VM/TLB controls, cursor state, scaling, color conversion, gamma/blending LUTs, DPP memory power controls, DPP top-level control, and display performance counters.

Every visible `*_BASE_IDX` in this chunk has value `2`. In this driver family that feeds the SOC15 address calculation as `reg + DCE_BASE.instance[0].segment[reg##_BASE_IDX] + inst_offset`. If an offset or base index is wrong, the driver can access the wrong hardware register even if the field mask and shift are correct.

## Dependencies

- File-level header guard and licensing context are outside this chunk at the top of `dcn_3_1_5_offset.h`.
- Field placement depends on the paired generated header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`. For example, in-range names such as `HUBP2_DCSURF_SURFACE_CONFIG`, `HUBPREQ3_DCN_TTU_QOS_WM`, `DSCL1_SCL_MODE`, and `CM2_CM_GAMCOR_RAMB_REGION_10_11` have corresponding shift/mask macros there.
- DCN315 integration includes this header from `dmub/src/dmub_dcn315.c`, `dc/irq/dcn315/irq_service_dcn315.c`, `dc/gpio/dcn315/hw_factory_dcn315.c`, `dc/gpio/dcn315/hw_translate_dcn315.c`, and `dc/resource/dcn315/dcn315_resource.c`.
- `dcn315_resource.c` combines these offset macros with display block register-list macros, notably `HUBP_REG_LIST_DCN30(id)` from `dc/hubp/dcn30/dcn30_hubp.h` and `DPP_REG_LIST_DCN30(id)` plus `DPP_REG_LIST_SH_MASK_DCN30(...)` from `dc/dpp/dcn30/dcn30_dpp.h`.
- SOC15 address calculation depends on `DCE_BASE` and helpers in `dc/dm_services.h`; this chunk provides the `reg...` and `reg..._BASE_IDX` operands expected by those helpers.
- Many offsets match sibling ASIC headers such as DCN 3.1.2, 3.1.6, 3.2.x, and 3.5.x, indicating the generated register database is shared across closely related IP versions. That similarity is useful for comparison but should not be treated as authoritative over this DCN 3.1.5 file.

## Risks And Invariants

- Register offsets are hardware ABI. Any manual edit to a hex value, prefix, instance number, or base index can silently redirect MMIO operations.
- The `reg` prefix matters for direct users of `dm_read_reg_soc15`/`dm_write_reg_soc15`; other macros may paste `mm` prefixes in related generated headers, so prefix conventions must match each consumer macro family.
- The instance suffixes encode hardware block instances. `HUBP2`/`HUBPREQ2`/`CURSOR0_2` and `CM2`/`DSCL2` are distinct from the otherwise similar instance 0/1/3 definitions.
- Repeated blocks are not safe to bulk-edit by pattern alone. Offsets differ by instance and block, perfmon base ranges are separate from functional block base ranges, and DPP color-module tables are long enough that truncation or duplication errors are easy.
- The chunk boundary splits a register/base-index pair at the end. A chunk-local parser that requires pairs would incorrectly report `regCM2_CM_GAMCOR_RAMB_REGION_10_11` as missing its base index unless it reads line 5165.
- The beginning is also mid-block: the `HUBPREQ1` address-block comment and earlier address/pitch/meta-surface registers are outside the requested range. This chunk cannot by itself describe the whole `HUBPREQ1` register table.
- Generated spelling and naming, including names like `GAMCOR_RAMA/RAMB`, `BLNDGAM`, `DMDATA`, `TTU`, and chroma-suffixed `_C` registers, should be preserved exactly because downstream macros paste these tokens.

## Unresolved Cross-Chunk References

- Lines before 2654 contain the start of `HUBPREQ1`, including the address-block comment, base address, pitch, VMID, surface address, meta-surface address, surface control, and flip-control definitions.
- Line 5165 and following complete the visible `CM2_CM_GAMCOR_RAMB_REGION_10_11` pair, finish the remaining `CM2` `GAMCOR_RAMB` regions, and continue into `CM2_BLNDGAM` and later DPP2/DPP3 blocks.
- The final file-level `#endif` and any later register families are outside this chunk, so file completeness cannot be validated from this range alone.
- Field semantics for each offset require the companion `dcn_3_1_5_sh_mask.h` entries and the display driver code that chooses register values. This chunk only provides addresses, not bit layouts or programming sequences.
- The upstream generator or register database that produced this table is not present in the chunk, so the source of truth for whether gaps and repeated instance layouts are intentional remains outside this local view.
