# Chunk Research: chunk_1076793dce5c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`
Line range: 1-2374

## Scope And Purpose

This chunk is the opening portion of an AMDGPU MMHUB 4.1.0 generated register field header. It begins with the AMD permissive license, the include guard `_mmhub_4_1_0_SH_MASK_HEADER`, and the `mmhub_dagb_dagbdec` address block. The visible API surface is entirely preprocessor constants: field shift macros named `REGISTER__FIELD__SHIFT` and bitmask macros named `REGISTER__FIELD_MASK`.

There are no C functions, structs, enums, inline helpers, runtime branches, or local data objects in this chunk. Its purpose is to publish bit positions and masks that other AMDGPU register programming code can combine with corresponding MMHUB register offset definitions.

Within lines 1-2374 the chunk defines 2,177 preprocessor macros: one include-guard macro, 1,101 `__SHIFT` constants, and 1,075 `_MASK` constants. The chunk covers almost all `DAGB0_*` field definitions and ends immediately after starting `DAGB1_RDCLI0`.

## Exported API Surface

The header exports raw C preprocessor symbols. Consumers normally use these with register read/modify/write helpers, shifting field values by `*_SHIFT` and masking with `*_MASK`.

Main visible groups:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI23`: read client routing and bandwidth/OSD controls. Each client has fields for virtual channel, TLB credit checking, high/low urgency, max/min bandwidth enable and value, OSD limiter enable, and max OSD.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI23`: write client equivalents with the same repeated field layout as read clients.
- `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`: global read/write client and virtual-channel bandwidth windows and round-robin controls.
- `DAGB0_RD_IO_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_WR_IO_CNTL`, `DAGB0_WR_GMI_CNTL`: priority override fields for IO and GMI paths, including override enable bits, priority values, client IDs, and common priority.
- `DAGB0_RD_ADDR_DAGB`, `DAGB0_WR_ADDR_DAGB`, `DAGB0_WR_DATA_DAGB`: enable, jump-ahead, self-init, identity, jump-mode, and write-data behaviors for DAGB address/data paths.
- Clock-gating groups: `DAGB0_RD_CGTT_CLK_CTRL`, `DAGB0_WR_CGTT_CLK_CTRL`, `DAGB0_L1TLB_RD_CGTT_CLK_CTRL`, `DAGB0_L1TLB_WR_CGTT_CLK_CTRL`, and `DAGB0_SDP_CGTT_CLK_CTRL` expose delay, hysteresis, minimum MGLS, CGLS disable, light-sleep disable, and busy override fields.
- Per-client burst/timer tables: `DAGB0_RD_ADDR_DAGB_MAX_BURST{0,1,2}`, `DAGB0_RD_ADDR_DAGB_LAZY_TIMER{0,1,2}`, `DAGB0_WR_ADDR_DAGB_MAX_BURST{0,1,2}`, `DAGB0_WR_ADDR_DAGB_LAZY_TIMER{0,1,2}`, `DAGB0_WR_DATA_DAGB_MAX_BURST{0,1,2}`, and `DAGB0_WR_DATA_DAGB_LAZY_TIMER{0,1,2}` map client groups 0-7, 8-15, and 16-23 into 4-bit fields.
- Virtual-channel controls: `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC5_CNTL`, `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC5_CNTL`, and IO/GMI VC controls expose storage credits, bandwidth limits, OSD limiter state, and max OSD values.
- Pending/busy state groups: read and write pending macros cover `ASK_PENDING`, `GO_PENDING`, `GBLSEND_PENDING`, `TLB_PENDING`, `OARB_PENDING`, `ASK2ARB_PENDING`, `ASK2DF_PENDING`, `OSD_PENDING`, `ASK_OSD_PENDING`, plus write DBUS pending groups.
- Credit and FIFO groups: `DAGB0_RD_TLB_CREDIT`, `DAGB0_WR_TLB_CREDIT`, `DAGB0_WR_DATA_FIFO_CREDIT_CNTL1`, `DAGB0_WR_ATOMIC_FIFO_CREDIT_CNTL1`, `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_RD_CREDITS_FULL`, and `DAGB0_WR_CREDITS_FULL`.
- Error and diagnostics groups: `DAGB0_SDP_ERR_STATUS`, `DAGB0_FATAL_ERROR_CLEAR`, `DAGB0_FATAL_ERROR_STATUS0` through `DAGB0_FATAL_ERROR_STATUS4`, `DAGB0_DAGB_DLY`, `DAGB0_CNTL_MISC`, `DAGB0_CNTL_MISC2`, reserves, L1 TLB register read/write control, and performance counter control/result fields.
- SDP groups: `DAGB0_SDP_RD_BW_CNTL`, `DAGB0_SDP_PRIORITY_OVERRIDE`, `DAGB0_SDP_RD_PRIORITY`, `DAGB0_SDP_WR_PRIORITY`, CLI-to-SDP VC maps, SDP enable/credits/reserve fields, request control, AON/misc controls, arbitration controls, latency sampling, and GPU snoop override controls.
- `DAGB1_RDCLI0`: only the first three shift macros are visible before the chunk ends.

## Control Flow

There is no executable control flow. The only preprocessor control flow is the include guard:

- `#ifndef _mmhub_4_1_0_SH_MASK_HEADER`
- `#define _mmhub_4_1_0_SH_MASK_HEADER`

The matching `#endif` is outside this chunk. Inclusion behavior is therefore unresolved until a later chunk confirms the guard closes correctly. All other visible lines are comments or `#define` constants.

## State Model

This chunk has no mutable state of its own. It models hardware state indirectly through bit layouts for memory-mapped MMHUB DAGB registers.

State categories represented by the macros include:

- Per-client read/write configuration for 24 DAGB0 clients.
- Per-VC bandwidth, credit, priority, and OSD limiter state.
- Clock gating and busy override state for DAGB, L1TLB, and SDP paths.
- Pending/busy indications for client request pipelines.
- FIFO fullness/emptiness and credit fullness observations.
- Performance counter select, enable, clear, trigger, and result fields.
- SDP request, priority, reserve-credit, arbitration, misc, error, and latency-sampling state.
- Fatal-error status state containing validity, client ID, address fragments, tags, VF/VFID, operation/unit fields, security level, memory/logging/error cause bits, and priority/chain/full/drop details.

The macros do not validate values placed into fields. Callers must keep writes within each mask's width and must understand whether a field is read-only, write-only, write-one-to-clear, sticky, or side-effecting from the hardware specification or companion driver code.

## Dependencies And Integration

Visible direct dependencies are minimal: this chunk does not include other headers. It depends on C preprocessing and the convention used across AMDGPU generated ASIC register headers.

Expected integration dependencies outside this chunk:

- Corresponding MMHUB 4.1.0 offset headers, likely in the same directory, are needed to pair `DAGB0_*` field masks with actual register addresses such as `regDAGB0_*`.
- AMDGPU register access helpers and bitfield helper macros likely consume these constants when programming or decoding MMHUB hardware state.
- Other generated MMHUB versions in the tree expose similar symbol families; consumers must include the version that matches the target ASIC IP block.

The `L` suffix on mask constants makes them long integer constants. Consumers should still be careful about type width and signedness when combining full-width masks such as `0xFFFFFFFFL` or high-bit masks such as `0x80000000L`.

## Risks And Edge Cases

- Generated header drift is high risk. A single incorrect mask or shift silently corrupts hardware register programming or diagnostics.
- Several visible field names have a `__SHIFT` macro but no matching `_MASK` macro in this chunk. These may be intentional reserved/omitted fields, generator omissions, or masks that appear outside the chunk. Visible examples include `DAGB0_RD_CNTL_MISC__IO_BYPASS_COMPRESSION`, `DAGB0_WR_CNTL_MISC__FORCE_BYPASS_DCC`, `DAGB0_WR_CNTL_MISC__DCC_FORCE_BYPASS_128B`, `DAGB0_WR_CNTL_MISC__MAP_COMP_MODE0`, `DAGB0_SDP_ERR_STATUS__SDP_RDRSP_METADATA_ERROR`, `DAGB0_SDP_ERR_STATUS__WR_DATAPARITY_ERROR`, `DAGB0_CNTL_MISC__CLI_FATAL_EDGE_MODE`, several `DAGB0_SDP_REQ_CNTL` 64-byte alignment/upsize fields, and several `DAGB0_FATAL_ERROR_STATUS4` fields.
- `DAGB0_RDCLI_ASK2DF_PENDING__NUM` and `DAGB0_WRCLI_ASK2DF_PENDING__NUM` have only shift macros visible, unlike neighboring pending groups that have `BUSY_MASK` fields.
- The chunk ends mid-register at `DAGB1_RDCLI0`, with only `VIRT_CHAN`, `CHECK_TLB_CREDIT`, and `URG_HIGH` shift macros visible. Any report for the whole file must merge this with the next chunk before treating `DAGB1_RDCLI0` as complete.
- Many groups are repeated by index. Manual edits to only one repeated client or VC definition are especially dangerous because inconsistencies are hard to spot in generated data.
- Some fields are status/clear/control fields in the same register families. Callers must not infer safe read-modify-write behavior from mask names alone, especially around `CLEAR_ERROR_STATUS`, fatal-error clear/status registers, busy override bits, and performance counter clear bits.
- Header include guard completion is outside this chunk, so standalone parsing of only this chunk would leave an unterminated conditional.

## Unresolved Cross-Chunk References

- The closing `#endif` for `_mmhub_4_1_0_SH_MASK_HEADER` is not visible in lines 1-2374.
- The complete `DAGB1_*` register field set starts at the end of this chunk and continues in later chunks.
- Any later `DAGB2_*`, additional address blocks, or repeated MMHUB instances are outside this chunk.
- Whether shift-only fields have masks later in the file cannot be determined from this chunk for fields whose register group is otherwise visible here; a whole-file merge should verify this against the complete generated header.
- Actual register offsets, base indices, access semantics, reset values, and hardware side effects are outside this `*_sh_mask.h` chunk and must be resolved from companion offset headers, register specs, and AMDGPU call sites.
