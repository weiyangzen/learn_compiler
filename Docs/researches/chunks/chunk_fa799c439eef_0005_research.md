# Chunk Research: chunk_fa799c439eef_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 9465-11828

## Scope

This chunk is a middle slice of the generated MMHUB 9.4.1 shift/mask header. It is data-only C preprocessor content: every exported item in the requested range is a `#define` for a register bitfield shift or mask, grouped by comment headers naming the register.

The range begins at `MMEA0_ADDRNORM_OFFSET_ADDR5`, immediately after the corresponding base and limit address definitions from the prior chunk. It covers the rest of a large `MMEA0` address-normalization/address-decode and arbitration/control block, then starts a new address block comment, `addressBlock: mmhub_ea_mmeadec1`, for `MMEA1` DRAM arbitration fields. It ends inside `MMEA1_DRAM_WR_PRI_QUANT_PRI2`, after the first two threshold shift macros and before the remaining shifts and masks for that register.

## APIs And Data Defined

- The public API surface is 2,172 preprocessor constants: 1,087 `__SHIFT` macros and 1,085 `_MASK` macros.
- Macro names follow the generated field convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these with register offsets from `mmhub_9_4_1_offset.h` and MMIO field helper macros.
- The chunk has 190 visible register/comment headers. It contains no include guard lines, functions, structs, enums, typedefs, or inline logic.
- Most fields are 32-bit register fields, represented by hexadecimal bit positions and masks with an `L` suffix.

Major visible register families include:

- `MMEA0_ADDRNORM*`: high-address offset enable/offset for address range 5, DRAM/GMI hole controls, non-power-of-two channel-size configuration, and global DRAM/GMI controls.
- `MMEA0_ADDRDEC_*`: bank/miscellaneous decode configuration, DRAM and GMI address hash controls, harvest enable bits for forced bank values, three repeated address-decoder instances `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2`, plus `MMEA0_ADDRDEC_SELECT`.
- `ADDRDEC{0,1,2}` subfamilies: base addresses for `CS0`-`CS3` and `SECCS0`-`SECCS3`, masks for chip-select pairs, address geometry fields such as row/column/bank/rank counts, address-selection fields for bank, chip select, pseudo-channel, channel, bank group, and row-map selection.
- `MMEA0_IO_*`: IO read/write client-to-group maps for client IDs 0-31, combine-flush controls, group burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masking per client ID, and quantum priority thresholds.
- `MMEA0_SDP_*`: arbitration controls for DRAM, GMI, and final SDP arbitration, per-traffic priority fields, credit counts, tag/VCC/VCD reserve fields, and request control overrides.
- `MMEA0_MISC`, `MMEA0_MISC2`, and `MMEA0_LATENCY_SAMPLING`: relative arbitration priority switches, early write-return enables per virtual channel, link-manager thresholds/delays, chip-select group swapping/burst limits, IO priority enable, return swap mode, and sampler filters for DRAM/GMI/IO/read/write/atomic/VC traffic.
- `MMEA0_PERFCOUNTER*`: low/high counter fields, compare value, two counter configuration registers, and result-control fields for counter select, triggers, enable, clear, and saturation behavior.
- `MMEA0_EDC*`, `MMEA0_DSM*`, `MMEA0_EDC_MODE`, and `MMEA0_ERR_STATUS`: error detection/correction counters, diagnostic single-write/error-injection controls, EDC mode bits, and SDP error status/clear/busy/FUE fields.
- `MMEA0_CGTT_CLK_CTRL`: clock-gating/soft-stall/light-sleep override and delay/hysteresis fields.
- `MMEA1_DRAM_*`: the start of the second MMEA decode block's DRAM path, including read/write client-to-group maps, group-to-virtual-channel maps, lazy accumulation controls, CAM depth/reorder/refill controls, page-burst read/write limits, priority aging/queuing/fixed/urgency controls, and quantum priority threshold registers through the partial `MMEA1_DRAM_WR_PRI_QUANT_PRI2`.

## Control Flow

There is no runtime control flow in this chunk. Its effect is through compile-time macro expansion in AMDGPU MMHUB code.

Typical consuming flow:

1. A MMHUB 9.4.1 implementation includes `mmhub_9_4_1_offset.h` and this shift/mask header.
2. Register-access helper macros use the offset macro to select a register and the `__SHIFT`/`_MASK` macros to pack, update, extract, or test individual fields.
3. Driver initialization or debug/performance paths write address-decode, arbitration, clock-gating, error, or performance registers using these constants.
4. Hardware state changes occur only in the consumers; this header only supplies the field layout contract.

Incorrect values here can redirect the later bit manipulation inside a correct MMIO register. That can be as damaging as a wrong register offset because a write may set reserved bits, leave required fields unchanged, or corrupt neighboring fields.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Constants in this range describe hardware state for MMEA address normalization, DRAM/GMI/IO address decoding, bank/channel/chip-select hashing, request arbitration, priority aging and urgency, credit/tag reservation, error accounting, diagnostic injection, and clock gating.
- Repeated `MMEA0_ADDRDEC0`, `MMEA0_ADDRDEC1`, and `MMEA0_ADDRDEC2` groups imply parallel decoder-channel state with near-identical field layouts. Consumers must preserve the instance number when selecting which channel to program.
- Repeated client mapping fields pack 16 two-bit client group assignments into each `*_CLI2GRP_MAP0` or `*_MAP1` register. `MAP0` covers `CID0`-`CID15`; `MAP1` covers `CID16`-`CID31`.
- Priority and arbitration registers usually use four traffic groups, with repeated `GROUP0`-`GROUP3` fields for read and write paths. The visible DRAM, GMI, IO, and MMEA1 DRAM paths share this pattern.
- Error and diagnostic fields are split by internal memory/queue names such as command memory, data memory, page memory, return tags, DRAM/GMI/IO read/write paths, SEC/DED counts, and injected delay/data selectors.

## Dependencies

- The directly paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`; this chunk does not define register addresses by itself.
- Consumers need the AMDGPU register helper macros that understand the generated `REG__FIELD__SHIFT` and `REG__FIELD_MASK` naming pattern, such as field packing, masking, and register update helpers in the driver tree.
- The file belongs to the generated MMHUB ASIC register-header family. Nearby versions such as `mmhub_2_0_0_sh_mask.h` expose similar `MMEA0_*` layouts but not always identical field widths or register coverage, so cross-generation copy checks must be conservative.
- Runtime meaning depends on MMHUB/MMEA hardware documentation or the register database used to generate these headers. The source chunk exposes field names and bit positions, but not legal enum values, reset values, access permissions, or side effects.

## Risks And Invariants

- Shift/mask pairs are the core invariant. For each field, the mask must match the width implied by the field and the shift; mismatches compile cleanly but corrupt MMIO bit updates.
- Generated macro names are API. Token-pasting consumers require exact register and field spelling, including instance numbers, traffic path names (`DRAM`, `GMI`, `IO`), and suffixes (`CS01`, `CS23`, `SECCS01`, `SECCS23`).
- Repeated decoder blocks are easy to mis-edit. `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` have parallel groups where a single copied prefix or missing instance update can target the wrong hardware decoder.
- Several fields intentionally occupy full or nearly full 32-bit masks, for example address masks and XOR masks. Static checks that assume small fields may falsely flag these.
- Some fields are one-bit control enables next to multi-bit values with related names, such as harvest force enable/value pairs and error-injection enable/delay selectors. Using the value mask where an enable mask is expected would silently change hardware behavior.
- The line range starts and ends mid-logical register sequence. Chunk-local validation must account for the missing earlier `MMEA0_ADDRNORM_BASE_ADDR5` and `MMEA0_ADDRNORM_LIMIT_ADDR5` fields and the missing later `MMEA1_DRAM_WR_PRI_QUANT_PRI2` completion.
- Error-injection and EDC/DSM fields are high-risk if used outside diagnostic paths because they can alter error reporting or inject hardware faults.
- Clock-gating override bits in `MMEA0_CGTT_CLK_CTRL` can affect power/performance behavior if programmed incorrectly.

## Unresolved Cross-Chunk References

- Lines before 9465 contain the start of the `MMEA0_ADDRNORM_BASE_ADDR5`/`LIMIT_ADDR5`/`OFFSET_ADDR5` address-range sequence and earlier `MMEA0` blocks. This chunk only sees the offset register for range 5.
- Lines after 11828 contain the remaining fields for `MMEA1_DRAM_WR_PRI_QUANT_PRI2`, beginning with `GROUP2_THRESHOLD__SHIFT`, `GROUP3_THRESHOLD__SHIFT`, and all threshold masks, followed by additional `MMEA1` GMI/IO/SDP/misc/perf/error definitions and the rest of the header.
- Field usage cannot be fully resolved from this chunk. The MMHUB 9.4.1 C implementation files, register-table macros, and any firmware/diagnostic paths that program MMEA registers are outside the requested range.
- Legal values for packed fields such as virtual channel, priority coefficients, urgency modes, arbitration modes, client group IDs, EDC modes, and error status encodings are not declared in this chunk.
- The generator source for `mmhub_9_4_1_sh_mask.h` is not visible here, so the authoritative reason for field omissions, reserved gaps, and differences from older MMHUB generations remains external.
