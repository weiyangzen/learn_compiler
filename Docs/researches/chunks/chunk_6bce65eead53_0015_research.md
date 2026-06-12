# Chunk Research: chunk_6bce65eead53_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`  
Line range: 33188-35553

## Scope

This chunk is a generated-style MMHUB 9.4.1 shift/mask header slice. It exposes C preprocessor constants for hardware register fields in the `MMEA5` address-decode/arbiter block and the beginning of the `MMEA6` block. Consumers combine these macros with the matching offset header to build MMIO register accesses, error-counter extraction tables, and field updates.

The range is data-only preprocessor content: 2,171 `#define` entries, covering 1,086 `__SHIFT` constants, 1,085 `_MASK` constants, and 193 visible register macro groups. There are no functions, structs, enums, branches, loops, runtime allocations, or direct register reads/writes in this slice.

The chunk begins mid-register with the last two masks for `MMEA5_GMI_WR_PRI_QUANT_PRI1`, then covers complete `MMEA5` address normalization, address decode, IO arbitration, SDP arbitration, miscellaneous, latency/perf, EDC/RAS, DSM/error-injection, clock-control, error-status, and selector groups. It then crosses the generated address-block boundary comment `addressBlock: mmhub_ea_mmeadec6` and covers the first `MMEA6` DRAM arbitration groups through the first three shift fields of `MMEA6_DRAM_PAGE_BURST`.

## APIs And Data Defined

The public API is a flat macro namespace:

- `REGISTER__FIELD__SHIFT` gives the field low-bit position.
- `REGISTER__FIELD_MASK` gives the field bit mask, normally as an `L`-suffixed hexadecimal literal.

Major field families in this chunk:

- `MMEA5_GMI_WR_PRI_QUANT_PRI1/2/3`: GMI write priority quantum threshold fields for groups 0-3. The chunk starts with only the group 2 and group 3 masks for `PRI1`; `PRI2` and `PRI3` are complete in-range.
- `MMEA5_ADDRNORM_BASE_ADDR0-5`, `MMEA5_ADDRNORM_LIMIT_ADDR0-5`, and odd-numbered `MMEA5_ADDRNORM_OFFSET_ADDR1/3/5`: address-range valid bits, legacy MMIO-hole enable, interleave channel/die/socket selectors, interleave address selector, base/limit address fields, destination fabric IDs, and high-address offset enable/value fields.
- `MMEA5_ADDRNORMDRAM_HOLE_CNTL`, `MMEA5_ADDRNORMGMI_HOLE_CNTL`, `MMEA5_ADDRNORMDRAM_NP2_CHANNEL_CFG`, and `MMEA5_ADDRNORMGMI_NP2_CHANNEL_CFG`: DRAM/GMI hole-valid and hole-offset fields plus non-power-of-two channel-size encodings.
- `MMEA5_ADDRDEC_BANK_CFG` and `MMEA5_ADDRDEC_MISC_CFG`: bank masks, bank-group selection/interleave, channel/stack/die/sid/xor selector fields, address-reversal controls, DRAM high-address remap, row-offset, and row-remapping controls.
- `MMEA5_ADDRDECDRAM_*` and `MMEA5_ADDRDECGMI_*`: DRAM and GMI hash controls for banks 0-5, pseudo-channel, secondary pseudo-channel, chip-select 0/1, and harvest enables for channels 0-5 plus secondary channels.
- `MMEA5_ADDRDEC0_*`, `MMEA5_ADDRDEC1_*`, and `MMEA5_ADDRDEC2_*`: three address decoder instances with base addresses for chip-select and secondary chip-select ranges, address masks, chip-select configuration, address bit selectors, column selector low/high fields, and row-mask selectors.
- `MMEA5_ADDRNORMDRAM_GLOBAL_CNTL` and `MMEA5_ADDRNORMGMI_GLOBAL_CNTL`: global enables for DRAM/GMI address normalization and non-power-of-two channel configuration.
- `MMEA5_IO_RD_CLI2GRP_MAP0/1` and `MMEA5_IO_WR_CLI2GRP_MAP0/1`: two-bit client-to-group mappings for client IDs 0-31 for IO reads and writes.
- `MMEA5_IO_RD_COMBINE_FLUSH` and `MMEA5_IO_WR_COMBINE_FLUSH`: flush, timer, and threshold fields for IO read/write combining.
- `MMEA5_IO_GROUP_BURST`, `MMEA5_IO_RD_PRI_*`, and `MMEA5_IO_WR_PRI_*`: read/write group burst limits, priority aging, queuing, fixed priority, urgency coefficients/modes, urgency masking for 32 clients, and priority quantum thresholds.
- `MMEA5_SDP_ARB_DRAM`, `MMEA5_SDP_ARB_GMI`, and `MMEA5_SDP_ARB_FINAL`: SDP arbitration mappings for virtual channels, memory/GMI/IO source selection, priority mode, round-robin controls, timeout thresholds, DRAM/GMI grouping, and RRET/WRET return arbitration.
- `MMEA5_SDP_*_PRIORITY`, `MMEA5_SDP_CREDITS`, `MMEA5_SDP_TAG_RESERVE*`, `MMEA5_SDP_VCC_RESERVE*`, `MMEA5_SDP_VCD_RESERVE*`, and `MMEA5_SDP_REQ_CNTL`: SDP port priority fields, credit counts, tag and VC reserve thresholds, and request control bits.
- `MMEA5_MISC` and `MMEA5_MISC2`: relative priority controls across DRAM/GMI/IO arbiters, early write-return enables for VC0-VC7, link-manager dynamic mode and thresholds, chip-select favoritism/switching, chip-select group swap, burst-limit data, IO read/write priority enable, and RRET swap mode.
- `MMEA5_LATENCY_SAMPLING`: sampling enable/clear/status, unit ID, MAM/RLC/MGPU selectors, destination ID, SDP tag selection, SDP write flags, sampled latency value, request writer, and write client ID.
- `MMEA5_PERFCOUNTER_LO/HI`, `MMEA5_PERFCOUNTER0_CFG`, `MMEA5_PERFCOUNTER1_CFG`, and `MMEA5_PERFCOUNTER_RSLT_CNTL`: perf-counter low/high readback payloads, event selection, enable/clear, counter ID, and counter-result selection.
- `MMEA5_EDC_CNT`, `MMEA5_EDC_CNT2`, and `MMEA5_EDC_CNT3`: SEC/DED/SED count fields for DRAM read/write command/data/page memories, IO read/write command/data memories, GMI read/write command/data/page memories, RRET/WRET tag memories, and MAM D0-D3 memories.
- `MMEA5_DSM_CNTL`, `MMEA5_DSM_CNTLA`, `MMEA5_DSM_CNTL2`, and `MMEA5_DSM_CNTL2A`: DSM irritator data, single-write enables, error-injection enables, delay selection, and shared injection delay fields for the same command/data/page/tag/MAM memory classes.
- `MMEA5_CGTT_CLK_CTRL`: clock-gating on/off timing, spare fields, soft-stall overrides, light-sleep override, and soft override bits for write/read/return/register paths.
- `MMEA5_EDC_MODE`: count-FED-out, gate-FUE, DED mode, propagated-FED, and bypass fields.
- `MMEA5_ERR_STATUS`: SDP read/write response status, read response data status, read data parity error, clear-error status, busy-on-error, and FUE flag fields.
- `MMEA5_ADDRDEC_SELECT`: DRAM and GMI address-decoder channel start/end fields.
- `MMEA6_DRAM_RD_CLI2GRP_MAP0/1` and `MMEA6_DRAM_WR_CLI2GRP_MAP0/1`: two-bit client-to-group mappings for DRAM reads and writes, client IDs 0-31.
- `MMEA6_DRAM_RD_GRP2VC_MAP`, `MMEA6_DRAM_WR_GRP2VC_MAP`, `MMEA6_DRAM_RD_LAZY`, `MMEA6_DRAM_WR_LAZY`, `MMEA6_DRAM_RD_CAM_CNTL`, and `MMEA6_DRAM_WR_CAM_CNTL`: group-to-VC mappings, lazy accumulation delay/threshold/timeout/idle-max fields, CAM depths, reorder limits, and refill-chain bits.
- `MMEA6_DRAM_PAGE_BURST`: only the visible start of this register in-range, with `RD_LIMIT_LO`, `RD_LIMIT_HI`, and `WR_LIMIT_LO` shift fields. The remaining shift and all masks are after line 35553.

## Control Flow

There is no local control flow. The macros affect execution only after other C code token-pastes register and field names into MMIO helper structures or uses them in direct field extraction/update helpers.

The common consuming flow is:

1. `amdgpu/mmhub_v9_4.c` includes `mmhub_9_4_1_offset.h`, this `mmhub_9_4_1_sh_mask.h`, and `mmhub_9_4_1_default.h`.
2. Code names a register with `SOC15_REG_ENTRY(MMHUB, 0, mmREGISTER)` and a field with `SOC15_REG_FIELD(REGISTER, FIELD)`.
3. `SOC15_REG_FIELD` expands through the generated `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` constants in this header.
4. Runtime code reads the MMIO register, masks and shifts the value, then updates RAS/EDC counters or logs status.

For the visible EDC fields, `mmhub_v9_4_get_ras_error_count()` iterates table entries built from these macros, extracts `sec_cnt` and `ded_cnt` from a register value, logs nonzero subblock counts, and accumulates corrected/uncorrected error totals. `mmhub_v9_4_query_ras_error_count()` reads EDC counter registers and calls that extraction helper. `mmhub_v9_4_reset_ras_error_count()` reads the same counter registers to reset counters to zero. This runtime control flow is outside the header but depends directly on the EDC mask/shift values in this chunk.

Other register families in this chunk are hardware-definition API surface for MMHUB initialization, tuning, debug, RAS, and diagnostic code. The header itself does not decide which fields are programmed, when counters are sampled, or which interrupt/error status bits are cleared.

## State And Data Effects

This chunk has no writable software state and no side effects at include time. It describes mutable MMHUB hardware state:

- Address normalization state: valid address windows, base/limit ranges, fabric IDs, high-address offsets, legacy hole routing, interleave geometry, DRAM/GMI hole offsets, non-power-of-two channel sizing, and global address-normalization enables.
- Address decode state: bank masks, hash-bit enables, pseudo-channel/chip-select hashing, harvest masks, base/mask/config/select rows for multiple decoder instances, column selectors, and row-mask selectors.
- Arbitration state: client-to-group maps, group-to-VC maps, group burst limits, fixed/aging/queuing/urgency priority terms, urgency masks per client ID, priority quantum thresholds, SDP arbitration mode and request routing, and return-data arbitration preferences.
- Queueing/combine state: IO combine flush controls, lazy request accumulation for MMEA6 DRAM traffic, CAM depths, reorder limits, refill-chain controls, tag reserves, VC reserves, credits, and SDP request control.
- RAS/EDC state: SEC/DED/SED count fields across command/data/page/tag/MAM memories, EDC mode bits, error status flags, and read-to-clear EDC counter registers consumed by MMHUB RAS code.
- Debug and injection state: DSM irritator data, single-write enable bits, error-injection enables and delay selection, latency sampling selectors/status/value fields, perf-counter event/config/result fields, and clock-gating override fields.

Because this is a shift/mask header, these effects occur only when consumer code performs MMIO operations using the constants.

## Dependencies

- The matching register offsets and base-index constants are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`; this chunk supplies field layout only.
- Default reset values, where present, are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h`, not in this slice.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` includes this exact header and uses `MMEA5_EDC_CNT`, `MMEA5_EDC_CNT2`, `MMEA5_EDC_CNT3`, and later `MMEA6_*` EDC fields through `SOC15_REG_FIELD(...)` for RAS error extraction tables.
- `mmhub_v9_4.c` also depends on the generated offset names for `mmMMEA5_EDC_CNT`, `mmMMEA5_EDC_CNT2`, `mmMMEA5_EDC_CNT3`, `mmMMEA5_ERR_STATUS`, and the corresponding `MMEA6` registers. The field names in this chunk must match those table entries exactly.
- SOC15 register helper macros from `soc15.h`/`soc15_common.h` provide the token-pasting and MMIO-address mechanics that make these masks and shifts usable.
- The MMEA5 and MMEA6 register groups are part of a larger repeated MMEA0-MMEA7 hardware pattern. Adjacent chunks provide preceding `MMEA5` DRAM/GMI priority fields and subsequent `MMEA6` arbitration, EDC, DSM, clock, status, and selector fields.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask compiles cleanly but makes runtime code read, write, clear, or report the wrong hardware bits.
- Shift/mask pairs must agree on low bit and width. This is especially important for packed two-bit client maps, three-bit priority coefficients, eight-bit thresholds, base/limit address fields, address selectors, and EDC counters.
- Macro spelling is API surface. `SOC15_REG_FIELD(MMEA5_EDC_CNT, DRAMRD_CMDMEM_SEC_COUNT)` depends on exactly `MMEA5_EDC_CNT__DRAMRD_CMDMEM_SEC_COUNT_MASK` and `MMEA5_EDC_CNT__DRAMRD_CMDMEM_SEC_COUNT__SHIFT`.
- Repetition across address decoders and ranges is intentional. `MMEA5_ADDRDEC0_*`, `MMEA5_ADDRDEC1_*`, `MMEA5_ADDRDEC2_*`, and `MMEA6_*` groups should not be deduplicated or collapsed because they represent separate hardware registers.
- Some fields are status or clear controls, such as `CLEAR_ERROR_STATUS`, `BUSY_ON_ERROR`, `FUE_FLAG`, EDC count fields, and read-to-clear EDC counter registers used by RAS reset logic. Wrong masks can hide real errors, double-count errors, clear the wrong status, or report false subblock names.
- Error-injection and DSM fields are diagnostic/control fields. Misprogramming them can intentionally corrupt paths, alter timing, or enable single-write test behavior outside intended debug flows.
- Address normalization/decode fields control memory routing. Incorrect base/limit, interleave, hash, harvest, row/column, or chip-select selectors can produce invalid physical addressing or route traffic to the wrong destination fabric/channel.
- Arbitration and priority fields affect performance and fairness. Incorrect client-to-group, urgency, quantum, lazy, CAM, reserve, or SDP arbitration masks can cause starvation, unexpected latency, or unstable tuning behavior.
- The chunk starts and ends mid-register. Treating the visible line range as a complete register catalog would miss required fields for `MMEA5_GMI_WR_PRI_QUANT_PRI1` and `MMEA6_DRAM_PAGE_BURST`.

## Unresolved Cross-Chunk References

- Lines before 33188 contain the `MMEA5_GMI_WR_PRI_QUANT_PRI1` comment and the group 0/group 1 threshold shifts and masks; only group 2/group 3 masks are visible here.
- Lines before 33188 also contain earlier `MMEA5` DRAM/GMI read/write arbitration and priority families needed for a complete MMEA5 arbiter view.
- Lines after 35553 contain the rest of `MMEA6_DRAM_PAGE_BURST`, including `WR_LIMIT_HI__SHIFT` and all four burst-limit masks.
- Lines after 35553 also contain the remaining `MMEA6` DRAM priority, IO/GMI, SDP, miscellaneous, EDC/RAS, DSM, clock-control, status, selector, and later generated MMEA blocks needed for a complete MMEA6 view.
- Register access permissions, reset values, reserved-bit policy, and legal enumerated values are not represented in this shift/mask slice. They must be resolved from the offset/default headers, ASIC register specifications, or consuming driver code.
- The visible `MMEA5_ADDRDEC_SELECT` fields identify start/end channel indices, but the higher-level mapping from those indices to physical memory/fabric topology is outside this chunk.
- The RAS tables in `mmhub_v9_4.c` show concrete use of `MMEA5_EDC_*` fields, but analogous use of most address-decode, arbitration, latency, perf-counter, DSM, and MMEA6 DRAM fields is not visible in this chunk alone.
