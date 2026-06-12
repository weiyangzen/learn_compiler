# Chunk Research: chunk_315e04cd3de1_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 21252-23614

## Scope

This chunk is a generated AMD MMHUB 9.4.1 shift/mask header slice. It contains preprocessor constants for hardware register bitfields: `*_SHIFT` macros provide bit positions and `*_MASK` macros provide raw bit masks, usually with an `L` suffix. There are no C functions, structs, enums, variables, includes, or executable statements in this range.

The requested range starts in the middle of `MMEA4_GMI_WR_PRI_URGENCY`, covers the remainder of the visible `mmhub_mmea4` register field masks, then enters the next address block marker `mmhub_pctldec0`. It ends inside `PCTL0_MMHUB_DEEPSLEEP_IB`, after the `DS0` through `DS9` shift definitions and before that register's remaining fields or masks.

Within the range there are 2,171 `#define` lines: 1,088 shift definitions and 1,083 mask definitions. The small imbalance is caused by the arbitrary chunk boundaries at the beginning and end.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU MMHUB register access code. The visible macro pattern is:

- `MMEA4_<REGISTER>__<FIELD>__SHIFT`
- `MMEA4_<REGISTER>__<FIELD>_MASK`
- `PCTL0_<REGISTER>__<FIELD>__SHIFT`
- `PCTL0_<REGISTER>__<FIELD>_MASK`

Major groups visible in this chunk:

- Tail of `MMEA4_GMI_WR_PRI_URGENCY`, plus read/write GMI urgency masking for client IDs `CID0` through `CID31`.
- GMI read/write quantum threshold registers `PRI_QUANT_PRI1` through `PRI_QUANT_PRI3`, each packing group 0-3 threshold fields.
- Address normalization ranges `MMEA4_ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, matching limit registers, and offset registers for selected ranges. These expose range valid bits, legacy MMIO hole enable, interleave channel/die/socket/address-select fields, base/limit addresses, destination fabric ID, and high-address offset controls.
- DRAM and GMI hole controls, non-power-of-two channel configuration, global hash interleave controls, and address-decode channel selection.
- Address decode configuration: bank masks/grouping, miscellaneous masks for pseudo-channel/channel/chip-select/rank-multiply fields, DRAM and GMI hash controls for banks, pseudo-channel, chip-select, and harvest forcing.
- Repeated address decoder instances `MMEA4_ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2`. Each instance defines base-address enable/address fields for primary and secondary chip selects, address masks, address geometry config, bank/row/column selectors, column high/low selectors, and row-mode selection for primary and secondary chip-select pairs.
- IO client grouping and IO arbitration controls: read/write `CLI2GRP_MAP0/1`, combine-flush timers, group burst limits, age/queue/fixed/urgency priority coefficients, urgency masks for all 32 CIDs, and quantum thresholds.
- SDP arbitration and priority controls: DRAM/GMI/final arbitration, DRAM/GMI/IO priority packing, request credits, virtual-channel tag/credit reserves, request pass/chain/domain overrides, and miscellaneous arbitration behavior such as relative priorities, early write return enables, link manager thresholds, and chip-select switching preferences.
- Latency and performance monitoring: sampler selectors for DRAM/GMI/IO/read/write/atomic/VC filters, 64-bit-style counter low/high fields, per-counter config, and result-control triggers.
- Error detection and correction: `EDC_CNT`, `EDC_CNT2`, and `EDC_CNT3` packed counters for single/double-error events across DRAM, GMI, IO, return-tag, page-memory, and MAM memories; `EDC_MODE` behavior bits; and `ERR_STATUS` fields for SDP response status, data status, parity error, clear, busy-on-error, and FUE flag.
- DSM/error-injection controls: `DSM_CNTL`, `DSM_CNTLA`, `DSM_CNTL2`, and `DSM_CNTL2A` fields for irritator data, single-write enable, error injection enable, delay selection, and shared injection delay across command/data/tag/page memories.
- Clock, miscellaneous, and address-decode selection controls: `CGTT_CLK_CTRL`, `MISC`, `MISC2`, and `ADDRDEC_SELECT`.
- Start of `mmhub_pctldec0`: `PCTL0_CTRL` power-gating/deep-sleep/idle-threshold/protection-fault/EA SDP ACK override/status fields, and the beginning of `PCTL0_MMHUB_DEEPSLEEP_IB` deep-sleep input bits.

## Control Flow

There is no local control flow. These macros are compile-time constants only.

Expected consuming flow outside this chunk is:

1. Include this generated `*_sh_mask.h` header alongside the matching MMHUB register-address header.
2. Select a register address macro from the companion address header.
3. Use the matching `SHIFT` and `MASK` definitions to pack field values, extract readback fields, or perform read/modify/write updates through AMDGPU register helpers.
4. Program related field groups in hardware-specific sequences defined elsewhere, for example address normalization before decode selection, priority mapping before arbitration behavior, or error-injection controls only under diagnostic paths.

This header does not encode register offsets, reset values, legal enum values, access type, polling loops, write-one-to-clear semantics, or required hardware ordering.

## State And Data Effects

This chunk has no software storage and changes no software or hardware state by itself. Its constants describe stateful MMHUB hardware fields that consumers may use to configure or observe:

- GMI and IO arbitration state, including client grouping, urgency masking, age/queue/fixed priority coefficients, quantum thresholds, burst limits, and read/write priority assignment.
- Address routing state, including normalized address ranges, destination fabric IDs, memory holes, interleave modes, DRAM/GMI hash behavior, harvested bank forcing, chip-select base/mask/config, row/column/bank selection, and address decoder channel ranges.
- SDP request and credit state, including arbitration between DRAM/GMI/IO, virtual-channel credit reservations, tag limits, pass-PW overrides, chain behavior, and inner-domain mode.
- Performance and latency observation state, including sampler filters, counter configuration, start/stop triggers, and counter result fields.
- Error monitoring and injection state for MMHUB internal memories, including SEC/DED/SED counters, DSM irritator data, single-write controls, delayed error injection, EDC mode, and response error status.
- Clock-gating and power-management-adjacent state through `CGTT_CLK_CTRL`, `PCTL0_CTRL`, and the partial deep-sleep input bit definitions.

Incorrect masks or shifts would not necessarily produce compile failures. They can silently corrupt adjacent hardware fields during read/modify/write operations, which may affect memory routing, fairness/latency, error reporting, diagnostic injection, MMHUB clock gating, or power-gating state.

## Dependencies

- The direct language dependency is the C preprocessor; this file contributes globally visible macros after inclusion.
- These field macros depend on the matching MMHUB 9.4.1 address-definition header for MMIO offsets. This chunk defines only bit positions and masks.
- Consumers depend on AMDGPU register helper conventions that pair `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` with register address macros.
- Semantic correctness depends on AMD hardware metadata for MMHUB 9.4.1. The visible names expose field intent, but not reset defaults, legal values, read/write permissions, side effects, or programming sequences.
- The `MMEA4_ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` families are generated as parallel instances with repeated field layouts. Any consuming code that parameterizes over decoder instance depends on that naming and packing symmetry.
- DRAM and GMI field families often appear as paired definitions with the same layout. Code that selects memory target type by prefix depends on those pairs remaining aligned.
- `PCTL0_*` belongs to a new `addressBlock: mmhub_pctldec0`, so consumers need the companion PCTL address definitions and any power-controller sequencing code outside this slice.

## Risks And Invariants

- The range is not self-contained. It starts after the comment and early shift definitions for `MMEA4_GMI_WR_PRI_URGENCY`, and it ends before `PCTL0_MMHUB_DEEPSLEEP_IB` masks.
- Bitfield integrity is the core invariant. Every mask must match its corresponding shift and width; many registers pack unrelated controls into one 32-bit value.
- Repeated patterns must stay consistent across read/write, DRAM/GMI/IO, and decoder-instance variants. A single out-of-family typo can break generic programming code that assumes symmetry.
- Full-width and high-bit masks such as `0x80000000L`, `0xFFFFFFFFL`, and `0xFFFFF000L` should preserve their suffix and width assumptions. Changing them can alter signedness or helper arithmetic.
- Reserved or undocumented fields are not explicitly labeled here, so consumers should preserve unknown bits unless hardware documentation says a write value is required.
- Error-injection and DSM controls are high risk. Accidentally enabling injection or single-write irritator behavior in normal paths could create artificial memory errors or misleading diagnostics.
- Address normalization and decode fields are high risk. Bad base/limit/mask/hash/interleave/chip-select programming can route memory transactions incorrectly or make portions of memory inaccessible.
- Clock-gating and PCTL fields are sequencing-sensitive. This header gives bit positions only; it does not state when power-gating, deep sleep, ACK overrides, or idle thresholds may safely be changed.
- Some names expose generated hardware terminology such as `GMI`, `SDP`, `VC`, `RRET`, `WRET`, `MAM`, `FUE`, `SED`, `DED`, and `DSM`. Their exact behavior must be resolved in hardware docs or call sites before modifying usage.

## Unresolved Cross-Chunk References

- The start of `MMEA4_GMI_WR_PRI_URGENCY`, including its comment and `GROUP0_URGENCY_*` shift definitions, is before line 21252.
- Earlier `MMEA4_GMI_*` priority/client-grouping context is outside this chunk, so this report cannot determine the full GMI arbitration configuration sequence.
- The chunk begins after the `mmhub_mmea4` address-block marker; the block start and earlier MMEA4 registers are outside this range.
- `PCTL0_MMHUB_DEEPSLEEP_IB` continues after line 23614. Its remaining shift fields, masks, and following PCTL0 registers are outside this chunk.
- The include guard, license, generator metadata, and file-level comments are outside this range.
- Matching register address macros are outside this slice, so offsets, address spaces, and access mechanisms cannot be mapped here.
- Runtime AMDGPU call sites are outside this chunk; they are needed to identify which fields are actively programmed, which are read-only status, and which are debug-only.
- Hardware documentation is outside this chunk; legal values, reset values, access permissions, side effects, and safe sequencing remain unresolved.
