# Chunk Research: chunk_08b0c497f408_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`
Line range: 1-2340

## Scope

This chunk is the opening slice of the generated MMHUB 2.3.0 shader/register bitfield mask header. It contains the license block, the start of the include guard `_mmhub_2_3_0_SH_MASK_HEADER`, and the beginning of the `mmhub_dagbdec` address block.

The range defines 2,185 preprocessor constants across 132 visible register headings. There are no functions, structs, enums, inline helpers, executable statements, or local variables. The macro API follows the standard AMD register-header convention: `REGISTER__FIELD__SHIFT` gives a field's low bit position, and `REGISTER__FIELD_MASK` gives the packed field mask. Consumers combine these definitions with register address constants from `mmhub_2_3_0_offset.h`.

## APIs And Data Defined

The chunk exports compile-time field metadata for MMHUB DAGB decoder read and write path registers:

- Read client arbitration entries `DAGB0_RDCLI0` through `DAGB0_RDCLI30`. Each client block has the same fields: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Read-side global and GMI controls: `DAGB0_RD_CNTL`, `DAGB0_RD_GMI_CNTL`, and `DAGB0_RD_ADDR_DAGB`. These expose SCLK/bandwidth windows, IO level selection, shared VC count, GMI credit/burst/timer fields, DAGB enable bits, jump-ahead control, self-init control, `WHOAMI`, and read jump mode.
- Read-side per-output and per-client burst/timer tables: `DAGB0_RD_OUTPUT_DAGB_MAX_BURST`, `DAGB0_RD_OUTPUT_DAGB_LAZY_TIMER`, and `DAGB0_RD_ADDR_DAGB_{MAX_BURST,LAZY_TIMER}0` through `3`. These pack eight 4-bit VC or client fields per register, covering VC0-VC7 and client0-client31.
- Read-side clock gating controls: `DAGB0_RD_CGTT_CLK_CTRL`, `DAGB0_L1TLB_RD_CGTT_CLK_CTRL`, and `DAGB0_ATCVM_RD_CGTT_CLK_CTRL`. These share `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and several `LS_OVERRIDE*` fields.
- Read-side VC and credit/status registers: `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC7_CNTL`, `DAGB0_RD_CNTL_MISC`, `DAGB0_RD_TLB_CREDIT`, `DAGB0_RD_RDRET_CREDIT_CNTL`, `DAGB0_RD_RDRET_CREDIT_CNTL2`, and six `DAGB0_RDCLI_*_PENDING` status registers.
- Write client arbitration entries `DAGB0_WRCLI0` through `DAGB0_WRCLI30`, with the same client field layout as the read-client blocks.
- Write-side global, GMI, DAGB, clock-gating, address DAGB, data DAGB, VC, miscellaneous, and TLB credit metadata: `DAGB0_WR_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, `DAGB0_WR_OUTPUT_DAGB_*`, `DAGB0_WR_*_CGTT_CLK_CTRL`, `DAGB0_WR_ADDR_DAGB_{MAX_BURST,LAZY_TIMER}0` through `3`, `DAGB0_WR_DATA_DAGB`, `DAGB0_WR_DATA_DAGB_{MAX_BURST,LAZY_TIMER}0` through `3`, `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC7_CNTL`, `DAGB0_WR_CNTL_MISC`, and the complete `DAGB0_WR_TLB_CREDIT` block.

Several register families are intentionally repetitive. The `RDCLI` and `WRCLI` families expose 31 numbered client slots in this chunk, while burst and lazy-timer tables pack client ranges 0-7, 8-15, 16-23, and 24-31 into numbered registers. The repeated spelling and suffixes are part of the API because token-pasting register helpers and generated tables depend on exact macro names.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor only publishes constants; it does not branch, call, allocate, or access memory.

Typical consumer flow is indirect:

1. MMHUB 2.3.0 implementation code includes `mmhub_2_3_0_offset.h` for register addresses and this `mmhub_2_3_0_sh_mask.h` header for field metadata.
2. Driver code uses common AMDGPU bitfield helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent mask/shift expressions to assemble 32-bit register values.
3. The assembled values are written to MMIO registers, or readback values are decoded with the same masks and shifts.

The semantics represented by this chunk are DAGB arbitration and credit programming rather than software algorithm control: selecting virtual channels, enabling TLB credit checks, setting urgency thresholds, bandwidth limits, outstanding request limits, credit pools, per-client burst/timer values, and low-power clock-gating override behavior.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layouts for mutable MMHUB hardware state:

- `DAGB0_RDCLI*` and `DAGB0_WRCLI*` fields describe per-client arbitration policy, bandwidth throttling, urgency, TLB-credit checking, and OSD limiter configuration.
- `DAGB0_RD_CNTL` and `DAGB0_WR_CNTL` describe global DAGB read/write scheduler parameters such as SCLK frequency encoding, bandwidth windows, IO level override, and shared virtual-channel count.
- `DAGB0_*_GMI_CNTL`, `*_VC*_CNTL`, `*_TLB_CREDIT`, and `*_CNTL_MISC` describe credit accounting for storage, EA, IO, TLBs, return paths, and virtual channels.
- `DAGB0_*_DAGB_MAX_BURST*` and `DAGB0_*_DAGB_LAZY_TIMER*` describe packed per-VC or per-client tuning tables.
- `DAGB0_*_CGTT_CLK_CTRL` fields describe clock-gating timing and override state for DAGB, L1TLB, and ATCVM read/write subblocks.
- `DAGB0_RDCLI_*_PENDING` status masks describe full-width pending/busy status bitmaps for different read-client pipeline stages.

If a value in this chunk is wrong, the failure is not local memory corruption in this header. The practical effect is misprogrammed hardware state in consumers, which can surface as memory-hub stalls, unfair arbitration, incorrect throttling, broken clock-gating behavior, or invalid status decoding.

## Dependencies

- Direct MMHUB 2.3.0 C consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`; both include `mmhub/mmhub_2_3_0_offset.h` and `mmhub/mmhub_2_3_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_offset.h` supplies the matching register address constants. This chunk only supplies field shifts and masks, so absolute MMIO addresses cannot be derived here.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_default.h` is the sibling default-value header for this generated register set.
- Common AMDGPU register access macros are external dependencies. They expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names and often construct those names with token pasting.
- The values are ASIC-specific contract data. Similar DAGB register families exist in other `mmhub_*_sh_mask.h` headers, but those files are separate hardware maps and are not interchangeable with MMHUB 2.3.0.

## Risks And Invariants

- Numeric fidelity is the central invariant. A single wrong shift or mask can silently set, clear, or preserve the wrong hardware bits.
- Macro names are ABI-like for driver source. Renaming a register or field macro can break token-pasting consumers even if the numeric value remains unchanged.
- Repeated client and VC families must stay aligned by suffix. Copy/paste drift among `DAGB0_RDCLI*`, `DAGB0_WRCLI*`, `DAGB0_*_VC*_CNTL`, and client-range burst/timer tables would compile but target the wrong client or virtual channel.
- Packed 4-bit table registers rely on exact nibble placement from bit 0 through bit 31. Consumers must not assume a scalar field when a register actually holds eight client or VC fields.
- Several status fields use full-width `0xFFFFFFFFL` masks. Consumers should treat those as bitmaps, not narrow enumerations.
- Manual edits to this generated-style header risk divergence from the hardware register database, the matching offset header, and sibling generation headers.
- The include guard opens in this chunk but does not close here; chunk-local parsers must account for the rest of the header.

## Unresolved Cross-Chunk References

- The chunk ends immediately after completing `DAGB0_WR_TLB_CREDIT`; line 2341 starts the next register, `DAGB0_WR_DATA_CREDIT`, which is outside this requested range.
- Later chunks are needed for write data credit registers, write pending/status registers, later DAGB/MMHUB blocks, MMVM invalidation registers, MML2TLB registers, and the closing `#endif`.
- Register offsets, reset/default values, and base-index metadata are outside this chunk in `mmhub_2_3_0_offset.h` and `mmhub_2_3_0_default.h`.
- Actual programming paths that choose concrete field values are outside this header, primarily in MMHUB/DC implementation code and shared AMDGPU register helper layers.
