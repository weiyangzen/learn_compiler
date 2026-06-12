# Chunk Research: chunk_2438f8e0a70a_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 2729-5265

## Scope

This chunk is a generated AMD DCN 3.5.1 register offset header slice. It contains preprocessor macros only: each hardware register gets a `reg...` offset value and a paired `reg..._BASE_IDX` value, nearly always `2`. The visible purpose is to publish MMIO register IDs for the AMD display core blocks consumed by the DRM AMD display driver register-access tables.

The requested range contains 2,389 `#define` lines: 1,194 register-offset macros and 1,195 `_BASE_IDX` macros. The one extra base-index macro is the opening line, `regDCHUBBUB_DET3_CTRL_BASE_IDX`, whose matching `regDCHUBBUB_DET3_CTRL` offset is immediately before the chunk at line 2728.

## APIs

- Register-offset macros are the public API of this header slice. Callers include this file and use names like `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A`, `regDCN_VM_CONTEXT0_CNTL`, `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS`, `regDPP_TOP0_DPP_CONTROL`, or `regCM1_CM_CONTROL` as symbolic register addresses.
- Every visible register macro is paired with a `*_BASE_IDX` macro. In this chunk those base indexes all resolve to `2`, which identifies the register base array entry used by the AMD DC register-access helper layer.
- Lines 2744-2903 define DCHUBBUB hubbub/arbiter controls: memory power, arbitration watermarks A-D, self-refresh/Z8 and p-state watermarks, host VM, MALL, timeout, surface check, VTG controls, soft reset, clock, performance measurement, status, timeout interrupt, FMON, and indexed debug registers.
- Lines 2905-2924 define `DC_PERFMON6_*` counters for the DCHUBBUB perfmon address block.
- Lines 2927-3164 define DCN VM request-interface registers for VM contexts 0-15, including control and page-table base/start/end high/low pairs, plus default address and fault control/status/address registers.
- Lines 3168-4379 define four repeated HUBP/HUBPREQ/HUBPRET/cursor/perfmon instances for pipe indices 0-3. These expose surface configuration, tiling, viewport, request sizing, MALL, clocks, surface and metadata addresses, flip controls, cursor position/hotspot/color/dmdata, request-return status, and per-HUBP perf counters.
- Lines 4400-5203 define DPP0 and DPP1 blocks: DPP top control/CRC/host-read, CNVC format and color-keying/pre-CSC controls, cursor CNVC registers, DSCL scaler coefficient/tap/viewport/ratio/manual-replicate/memory-power controls, CM color-management controls and gamma-correction RAM programming registers, and DPP perfmon counters.
- Lines 5224-5265 begin DPP2 coverage with DPP top and the first CNVC_CFG2 registers through `regCNVC_CFG2_COLOR_KEYER_GREEN`; the rest of the CNVC_CFG2 block continues after this chunk.

## Control Flow

There is no executable control flow in this range. The only compile-time flow is C preprocessor substitution: driver code that references these macro names receives integer literal offsets, and code that references the paired `_BASE_IDX` receives the base-index literal.

The data organization has a structural flow by hardware block. Address-block comments introduce a register group and record the hardware block base address. Within repeated display-pipe blocks, the same logical register families recur with different instance numbers and offset ranges: HUBP0 starts at `0x05e5`, HUBP1 at `0x06c1`, HUBP2 at `0x079d`, HUBP3 at `0x0879`; DPP0 starts at `0x0cc5`, DPP1 at `0x0e30`, and DPP2 starts at `0x0f9b` in this slice.

## State

- The header itself stores no runtime state. It encodes static hardware state locations as preprocessor constants.
- The primary state modeled by the macros is display-engine register state: DCHUBBUB arbitration and memory-power state, VM context page-table/fault state, HUBP surface-address and flip state, cursor state, scaler state, color-management LUT/gamma state, and perfmon counter state.
- Register offsets are mostly monotonically increasing within each hardware address block, but gaps are meaningful and reflect undocumented, reserved, or out-of-scope hardware addresses. Examples include DCHUBBUB moving from `0x0541` to timeout registers at `0x0547`, HUBP0 skipping from `0x05f9` to measurement windows at `0x05fd`, and CNVC_CFG2 skipping `0x0fb2` after the color-keyer channel registers.
- Repeated instance state is encoded in macro names rather than arrays. For example, `HUBPREQ0_*` through `HUBPREQ3_*` and `CM0_*`/`CM1_*` represent separate hardware blocks with parallel register layouts.

## Dependencies

- Consumers depend on AMD display-core register access infrastructure that combines `reg...` offsets with `reg..._BASE_IDX` values. The specific access macros and register lists are outside this chunk.
- Field masks and shifts are not defined here; they are normally provided by sibling generated headers such as mask/shift files for the same ASIC register set.
- The meaning of each register is defined by AMD DCN 3.5.1 hardware documentation and generated register metadata. This file only exposes numeric offsets and block comments.
- The opening and closing chunk boundaries depend on neighboring chunks: line 2729 completes the `regDCHUBBUB_DET3_CTRL` pair begun before the slice, and line 5265 ends at the base-index pair for `regCNVC_CFG2_COLOR_KEYER_GREEN` while `regCNVC_CFG2_COLOR_KEYER_BLUE` continues at line 5266.
- Downstream C code may depend on exact macro spelling and generated instance numbering. Names like `regDC_PERFMON6_*`, `regDC_PERFMON8_*`, `regDC_PERFMON10_*`, and `regDC_PERFMON12_*` correspond to physical perfmon blocks, not a simple contiguous sequence in this slice.

## Risks

- Manual edits are high risk because this is generated hardware mapping data. A one-digit offset error or swapped instance suffix can redirect MMIO accesses to the wrong register and cause display corruption, hangs, or incorrect power/performance programming.
- The chunk boundary is not semantically aligned at either end. Any merge step must reconnect `regDCHUBBUB_DET3_CTRL_BASE_IDX` with the previous offset macro and `regCNVC_CFG2_COLOR_KEYER_GREEN_BASE_IDX` with the following CNVC_CFG2 continuation.
- The `_BASE_IDX` values are uniform in this chunk, which makes copy/paste errors hard to spot by inspection. Validation should compare against the generator source or the same ASIC's authoritative register database rather than only checking local formatting.
- Repeated HUBP and DPP blocks look mechanically similar but have different offset strides and associated perfmon block numbers. Treating them as identical arrays without preserving the generated offsets can break pipe-specific register programming.
- The header provides offsets but no type, access-width, reset-value, volatility, or read/write permission metadata. Call sites must get those constraints from other generated headers or driver knowledge.
- Gaps in offset ranges should not be compacted. They likely correspond to reserved hardware addresses or registers defined in other chunks/headers.

## Unresolved Cross-Chunk References

- The DCHUBBUB block starts before line 2729, including `regDCHUBBUB_DET3_CTRL` at line 2728 and earlier DCHUBBUB DCC/compbuf definitions.
- The DPP2 CNVC_CFG2 block continues after line 5265 with color-keyer blue, alpha LUT, pre-dealpha, pre-CSC, and additional conversion/color registers.
- Later chunks are needed to see the rest of DPP2 and any additional DPP/HUBP instances beyond those visible here.
- Sibling mask/shift headers are needed to map these offsets to individual bitfields such as watermark fields, VM fault status bits, flip controls, cursor controls, scaler coefficients, and color-management LUT programming fields.
- Driver source files that consume these macros, including generated register lists and AMD DC resource/hardware sequencing code, are outside this chunk; this slice cannot show which offsets are actively used on DCN 3.5.1 paths.
