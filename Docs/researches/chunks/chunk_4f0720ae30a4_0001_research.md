# Chunk Research: chunk_4f0720ae30a4_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`
Line range: 1-2364

## Scope

This chunk is the opening slice of the generated AMD MMHUB 3.3.0 shift/mask header. It starts with the AMD MIT-style license, opens the `_mmhub_3_3_0_SH_MASK_HEADER` include guard, declares the `mmhub_dagbdec` address block, and defines bit positions and masks for the first DAGB0 register families.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, executable statements, or local control flow. The visible definitions cover DAGB0 read clients, DAGB0 write clients, read/write arbitration and virtual-channel controls, address/data DAGB controls, clock-gating controls, TLB/data/fifo credits, pending/busy bitmaps, override registers, miscellaneous DAGB status/control bits, FIFO/fullness status, and the beginning of the performance counter block.

The chunk ends exactly after `DAGB0_PERFCOUNTER0_CFG__CLEAR_MASK`; the next line starts `DAGB0_PERFCOUNTER1_CFG`, so later performance-counter definitions are outside this report.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Within lines 1-2364 there are 2,179 `#define` lines: 1 include-guard macro, 1,089 field-shift macros, and 1,089 field-mask macros.
- Read client registers `DAGB0_RDCLI0` through `DAGB0_RDCLI30` share a repeated shape: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Read-side aggregate controls include `DAGB0_RD_CNTL`, `DAGB0_RD_IO_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_RD_ADDR_DAGB`, `DAGB0_RD_CGTT_CLK_CTRL`, `DAGB0_L1TLB_RD_CGTT_CLK_CTRL`, per-client address-DAGB max-burst/lazy-timer groups, `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC5_CNTL`, IO/GMI VC controls, read miscellaneous credit/control registers, TLB credits, read pending-status bitmaps, and read no-alloc override bitmaps.
- Write client registers `DAGB0_WRCLI0` through `DAGB0_WRCLI30` mirror the read-client field layout for virtual channel, TLB-credit checking, urgency thresholds, bandwidth limits, and OSD limits.
- Write-side aggregate controls include `DAGB0_WR_CNTL`, `DAGB0_WR_IO_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, `DAGB0_WR_CGTT_CLK_CTRL`, `DAGB0_L1TLB_WR_CGTT_CLK_CTRL`, write address-DAGB and data-DAGB max-burst/lazy-timer groups, write VC controls, write TLB/data/misc credits, write FIFO credit controls, write pending-status bitmaps, GPU snoop override bitmaps, and write no-alloc override bitmaps.
- Shared DAGB0 status/control definitions near the end cover delay injection (`DAGB0_DAGB_DLY`), bandwidth initialization (`DAGB0_CNTL_MISC`), busy overrides and parity/control bits (`DAGB0_CNTL_MISC2`), FIFO empty/full status, read/write credit-full status, `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, and `DAGB0_PERFCOUNTER0_CFG`.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by C code at compile time through register access helpers and token-pasting field helpers.

The typical consuming flow is:

1. A source file includes `mmhub_3_3_0_offset.h` for register offsets and `mmhub_3_3_0_sh_mask.h` for field layout.
2. Code reads or builds a 32-bit register value with helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
3. The field helper expands the register and field tokens into the matching `__SHIFT` and `_MASK` constants from this header.
4. The resulting value is shifted, masked, and written to or decoded from MMIO state.

This chunk therefore influences control flow indirectly: incorrect field constants can cause later initialization, fault handling, arbitration setup, credit programming, clock-gating setup, or diagnostic reads to manipulate the wrong bits.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes itself.
- Its constants describe bit layout for MMHUB DAGB0 hardware registers, so consumers can update subfields without clobbering unrelated bits.
- State affected by consumers includes DAGB0 read/write client virtual-channel routing, urgency thresholds, bandwidth limiters, OSD limits, priority override selection, DAGB enable/jump behavior, clock-gating and light-sleep controls, max-burst/lazy-timer policy, TLB/data/fifo credit allocation, pending/busy status interpretation, snoop/no-alloc override bitmaps, parity and busy override controls, FIFO fullness observation, and performance counter configuration.
- Many fields are single-bit enables or status flags, while others are packed multi-bit quantities. For example, the repeated client controls use packed 3-bit virtual-channel fields, 4-bit urgency thresholds, bandwidth fields, and high-bit OSD fields; pending/override registers expose full 32-bit bitmaps.
- The numeric suffixes in register names are part of the ABI-like macro surface. `RDCLI0` and `RDCLI30`, or `WR_ADDR_DAGB_MAX_BURST0` and `WR_ADDR_DAGB_MAX_BURST3`, are distinct generated register contracts even when their field shapes repeat.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_3.c` directly includes this header along with `mmhub_3_3_0_offset.h`. That file uses MMHUB register field helpers for VM/GART setup, cache/TLB programming, invalidation requests, and fault-status decoding.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` also include the matching MMHUB 3.3.0 offset and shift/mask headers for display resource register tables.
- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_offset.h`; it supplies register addresses, while this file supplies field encodings.
- Register access depends on AMDGPU/SOC15 macro infrastructure such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and related offset variants. Those helpers rely on exact macro spelling.
- Neighbor MMHUB generated headers such as `mmhub_3_0_1_sh_mask.h`, `mmhub_2_0_0_sh_mask.h`, and `mmhub_1_0_sh_mask.h` contain closely related register layouts, but this header is the MMHUB 3.3.0 contract and should not be mechanically substituted without ASIC validation.

## Risks And Invariants

- Exact generated-register-map fidelity is the primary invariant. A one-bit error in either a shift or mask can silently program the wrong hardware field.
- Every visible field in this chunk has both a `__SHIFT` and `_MASK` macro. The requested range preserves a balanced 1,089/1,089 pair count; future chunk-local validation should preserve that invariant.
- Repeated read/write client blocks are intentionally regular. Copy/paste or regeneration errors are risky because most macros compile even if a single client number, mask, or shift is wrong.
- The `L` suffix on masks is part of the generated style. Changing literal types can affect macro arithmetic on platforms or compiler modes where signedness/width matters.
- Full-width masks such as `0xFFFFFFFFL` represent 32-bit bitmaps. Treating them as scalar enables instead of per-client or per-status maps would lose information in consumers.
- Some controls are read-side only, write-side only, or have subtly different fields. For example, `DAGB0_RD_CNTL` includes `SHARE_VC_NUM`, while `DAGB0_WR_CNTL` instead has `UPDATE_FED` and `UPDATE_NACK`; read miscellaneous control exposes `UTCL2_VCI`, while write miscellaneous control exposes `HDP_CID`.
- The include guard opens in this chunk but closes later in the full file, so this slice is not a standalone compilable header.
- Manual edits are high-risk because consumers use token-pasting names rather than direct references to a central table. Renaming or reformatting macro identifiers can break builds even if numeric values are preserved.

## Unresolved Cross-Chunk References

- Lines after 2364 continue the same header with `DAGB0_PERFCOUNTER1_CFG`, `DAGB0_PERFCOUNTER2_CFG`, performance result controls, additional DAGB/SDP/MMVM/L1TLB/MMEA blocks, and the closing include guard.
- The matching offset definitions are outside this chunk, so absolute MMIO addresses and base-index behavior cannot be validated from this slice alone.
- The consuming register programming paths are outside this chunk. This report can identify field contracts but not which of the visible DAGB0 fields are actively programmed on every supported ASIC.
- Hardware reset values, legal value ranges beyond mask width, and side effects of fields such as busy overrides, clock-gating disables, parity checks, snoop overrides, and no-alloc overrides are not documented in this header.
- The generator or hardware register database that produced this file is not visible here, so repeated block regularity and any reserved gaps must be treated as generated ASIC data rather than inferred source logic.
