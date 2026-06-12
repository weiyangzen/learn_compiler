# Chunk Research: chunk_5b684fb5cf93_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`  
Line range: 1-2454

## Scope

This chunk is the first segment of a generated AMD MMHUB 2.0.0 register shift/mask header. It opens the license and include guard, then defines bitfield shift and mask constants for the start of the MMHUB register map. There are no C functions, types, variables, or executable statements in this chunk; its API surface is entirely C preprocessor definitions consumed by register access code elsewhere in the AMDGPU/DC driver.

The chunk contains about 2,163 `#define` entries: the include guard, roughly 2,002 `DAGB0_*` field macros, and the first 160 `MMEA0_*` field macros.

## APIs And Exports

The exported convention is:

- `<REGISTER>__<FIELD>__SHIFT`: bit position of a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: unshifted 32-bit mask for that field, usually with an `L` suffix.

The header must be used with sibling generated headers:

- `mmhub_2_0_0_offset.h` supplies register addresses such as `mmDAGB0_RDCLI0`, `mmDAGB0_CNTL_MISC2`, and `mmMMEA0_DRAM_RD_CLI2GRP_MAP0`.
- `mmhub_2_0_0_default.h` supplies reset/default values such as `mmDAGB0_RDCLI0_DEFAULT` and `mmMMEA0_DRAM_RD_CLI2GRP_MAP0_DEFAULT`.
- Consumers then combine offsets, masks, and shifts with SOC15 register helpers such as `RREG32_SOC15` and `WREG32_SOC15`.

Major exported blocks in this line range:

- Include guard `_mmhub_2_0_0_SH_MASK_HEADER`.
- `DAGB0_RDCLI0` through `DAGB0_RDCLI18`: repeated read-client controls with virtual channel, TLB credit checking, urgency thresholds, max/min bandwidth controls, OSD limiter enable, and max OSD fields.
- `DAGB0_RD_CNTL`, `DAGB0_RD_GMI_CNTL`, and `DAGB0_RD_ADDR_DAGB`: read-side global control fields for clock/windowing, GMI credit/level/burst/lazy timer, and DAGB enable/jump/self-init/identity fields.
- `DAGB0_RD_OUTPUT_DAGB_*`, `DAGB0_RD_ADDR_DAGB_*`, and `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC7_CNTL`: per-VC read burst, lazy timer, priority, bandwidth, and OSD definitions.
- `DAGB0_RD_CNTL_MISC`, `DAGB0_RD_TLB_CREDIT`, and several `DAGB0_RDCLI_*_PENDING` full-width busy indicators.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI18`: write-client controls mirroring the read-client layout.
- `DAGB0_WR_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, `DAGB0_WR_DATA_DAGB`, write-side burst/lazy/VC controls, TLB/data/misc credit fields, pending/busy indicators, and GPU snoop override fields.
- `DAGB0_DAGB_DLY`, `DAGB0_CNTL_MISC`, and `DAGB0_CNTL_MISC2`: delay, virtual-channel remap, bandwidth timing, and clock-gating-disable bitfields. `DAGB0_CNTL_MISC2__DISABLE_*_CG_MASK` fields are directly used by `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_0.c` when enabling/disabling and querying MMHUB clock gating.
- `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_WR_CREDITS_FULL`, and `DAGB0_RD_CREDITS_FULL`: full-width status masks.
- `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER0_CFG` through `DAGB0_PERFCOUNTER2_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL`: performance counter result/configuration fields.
- `DAGB0_RESERVE0` through `DAGB0_RESERVE131`: full-width reserved register masks.
- Start of address block `mmhub_mmea_mmeadec`, including `MMEA0_DRAM_RD_CLI2GRP_MAP0/1`, `MMEA0_DRAM_WR_CLI2GRP_MAP0/1`, `MMEA0_DRAM_RD_GRP2VC_MAP`, `MMEA0_DRAM_WR_GRP2VC_MAP`, `MMEA0_DRAM_RD_LAZY`, and the first two shift macros for `MMEA0_DRAM_WR_LAZY`.

## Control Flow

There is no runtime control flow in this chunk. All behavior is deferred to compile-time preprocessing and to downstream register-access code. The only structural control is the include guard opened on lines 21-22. The closing `#endif` is outside this chunk.

The practical downstream flow is:

1. Driver code includes the offset, shift/mask, and default headers for MMHUB 2.0.0.
2. Code reads or writes a register address from the offset header.
3. Field masks from this header are used to clear, test, or set specific bits.
4. Field shifts from this header are used when packing or unpacking multi-bit field values.

Visible example from the repository: `amdgpu/mmhub_v2_0.c` includes this header and uses `DAGB0_CNTL_MISC2__DISABLE_WRREQ_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_WRRET_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_RDREQ_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_RDRET_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_TLBWR_CG_MASK`, and `DAGB0_CNTL_MISC2__DISABLE_TLBRD_CG_MASK` to update and inspect MMHUB medium-grain clock gating.

## State Model

This chunk does not own mutable software state. It describes hardware state layout:

- DAGB read/write client configuration registers encode arbitration, urgency, bandwidth, TLB-credit, OSD, VC, burst, lazy timer, and pending/busy state.
- DAGB clock-gating and misc registers encode hardware clock-gating-disable bits and VC remapping/timing knobs.
- Performance counter fields encode selected counter source/range, mode, enable, clear, result width, and counter address.
- MMEA DRAM client-to-group, group-to-VC, and lazy-timing fields encode DRAM traffic grouping and request accumulation parameters.

The repeated client and VC definitions are highly regular. Most `RDCLI*` and `WRCLI*` registers share identical field positions and masks, which makes them suitable for table-driven or generated code but also means a single generator bug would replicate across many client definitions.

## Dependencies

Direct dependencies are minimal because this header includes no other file. Its correctness depends on external generated register metadata:

- The register names must match address definitions in `mmhub_2_0_0_offset.h`.
- The field layouts must match reset/default constants in `mmhub_2_0_0_default.h`.
- The macro names must match the SOC/IP version selected by AMDGPU and DC source files.
- Consumers rely on Linux/AMDGPU register helpers and field-manipulation idioms, not on helper functions in this header.

Known direct include sites from this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn30/irq_service_dcn30.c`

Sibling generated `mmhub_*_sh_mask.h` files define many same-named register-field macros for other IP versions. This makes include ordering and ASIC-specific source-file boundaries important: two MMHUB shift/mask headers with overlapping macro names should not be included into the same C translation unit unless their values are intentionally identical and guarded against redefinition problems.

## Risks

- Register programming risk: incorrect masks or shifts can silently write the wrong hardware bits, causing GPU memory hub faults, broken clock gating, invalid arbitration, performance counter errors, or hangs.
- Cross-header skew risk: offset/default headers and this shift/mask header are generated separately. If one is updated without the others, field names may still compile but target incorrect registers or values.
- Macro namespace risk: names such as `DAGB0_CNTL_MISC2__DISABLE_RDREQ_CG_MASK` are global preprocessor symbols. Other MMHUB IP-version headers contain same or similar macro names, so accidental mixed-version inclusion can produce macro redefinition warnings or incorrect constants.
- Reserved-register risk: `DAGB0_RESERVE*` entries expose full-width masks for reserved addresses. Downstream code should not treat their presence as permission to program reserved registers.
- Chunk-boundary risk: this line range ends in the middle of the `MMEA0_DRAM_WR_LAZY` register definition, so this chunk alone is not a complete description of that register.
- Generated-file maintenance risk: manual edits are fragile because the file is a generated hardware contract. Any correction should ideally come from the register database/generator rather than ad hoc source edits.

## Unresolved Cross-Chunk References

- The include guard opened in this chunk is not closed here; the closing `#endif` appears in a later chunk.
- `MMEA0_DRAM_WR_LAZY` starts at lines 2452-2454, but most of its shifts and all of its masks continue after this chunk.
- The remainder of `mmhub_mmea_mmeadec` continues after this chunk, including CAM controls, priority/page/return-bus fields, and additional MMEA/MHUB register families that are needed for a full-file MMHUB field summary.
- Later chunks are needed to identify all MMHUB 2.0.0 field families, verify whether more fields are directly consumed by driver code, and synthesize the final per-file report.
