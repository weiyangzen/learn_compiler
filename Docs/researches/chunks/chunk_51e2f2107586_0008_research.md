# Chunk Research: chunk_51e2f2107586_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`  
Line range: 16558-18907

## Scope

This chunk is a generated AMD MMHUB 9.4.1 register shift/mask header slice. It contains preprocessor constants only, with no executable C code. The exported API shape is the generated register-field naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Within the requested line range there are 2,179 `#define` constants. The slice starts inside the `MMEA2_IO_WR_CLI2GRP_MAP0` register group, continues through the rest of the visible `MMEA2` IO/arbitration/RAS/debug/address-decoder fields, introduces the `mmhub_ea_mmeadec3` address block, and then covers a large portion of `MMEA3` DRAM/GMI arbitration plus address normalization/address decode fields. It ends inside `MMEA3_ADDRDEC0_COL_SEL_LO_CS23`, before that register's remaining masks.

## Register Groups

Visible `MMEA2` groups:

- IO write client-to-group mapping continuation: the first visible line is `MMEA2_IO_WR_CLI2GRP_MAP0__CID15_GROUP_MASK`; the complete `MMEA2_IO_WR_CLI2GRP_MAP1` group follows for CIDs 16-31.
- IO combine, burst, and priority policy: `MMEA2_IO_RD_COMBINE_FLUSH`, `MMEA2_IO_WR_COMBINE_FLUSH`, `MMEA2_IO_GROUP_BURST`, age/queue/fixed/urgency priority coefficients, urgency masking for CIDs 0-31, and quantum priority thresholds for reads/writes.
- SDP arbitration and priorities: `MMEA2_SDP_ARB_DRAM`, `MMEA2_SDP_ARB_GMI`, `MMEA2_SDP_ARB_FINAL`, `MMEA2_SDP_DRAM_PRIORITY`, `MMEA2_SDP_GMI_PRIORITY`, `MMEA2_SDP_IO_PRIORITY`, credits, tag reserves, VCC/VCD reserves, and request control.
- Miscellaneous, latency, performance, and RAS/error controls: `MMEA2_MISC`, `MMEA2_LATENCY_SAMPLING`, `MMEA2_PERFCOUNTER_*`, `MMEA2_EDC_CNT`, `MMEA2_EDC_CNT2`, `MMEA2_EDC_CNT3`, `MMEA2_DSM_CNTL*`, `MMEA2_CGTT_CLK_CTRL`, `MMEA2_EDC_MODE`, `MMEA2_ERR_STATUS`, `MMEA2_MISC2`, and `MMEA2_ADDRDEC_SELECT`.

Visible `MMEA3` groups begin at the comment `addressBlock: mmhub_ea_mmeadec3`:

- DRAM arbitration: `MMEA3_DRAM_RD/WR_CLI2GRP_MAP0/1`, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, priority aging/queuing/fixed/urgency, and quantum priority thresholds.
- GMI arbitration: `MMEA3_GMI_RD/WR_CLI2GRP_MAP0/1`, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, priority aging/queuing/fixed/urgency, urgency masking for CIDs 0-31, and quantum priority thresholds.
- Address normalization and decode: `MMEA3_ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, matching limit registers, high-address offset registers for ranges 1/3/5, DRAM/GMI hole controls, non-power-of-two channel configs, bank/misc decode configuration, DRAM and GMI hash selectors, harvest enables, and the start of `MMEA3_ADDRDEC0_*` chip-select address decode fields.
- Chip-select address decode: base addresses for primary and secondary CS0-CS3, address masks for CS01/CS23 and secondary CS pairs, address geometry config for CS01/CS23, bank/row selectors, bank5 selectors, complete low-column selector for CS01, and a partial low-column selector for CS23.

## APIs And Data Contract

The constants are the local compile-time API for MMHUB register field access. They do not define register addresses themselves; those are paired from companion headers such as `mmhub_9_4_1_offset.h`. Consumers typically use helper macros such as `SOC15_REG_FIELD()` with these names, relying on the generated spelling to concatenate register and field names into mask/shift constants.

Important field contracts in this slice include:

- Client routing fields map client IDs into four request groups. The repeated map registers pack 16 two-bit group fields per register, covering CIDs 0-31 when combined with adjacent chunks.
- Group-to-VC and priority fields express request scheduling policy. The visible fields include group VC selection, aging rates, age coefficients, queuing/fixed/urgency coefficients, urgency modes, urgency per-CID masks, and quantum priority thresholds.
- Burst, lazy, CAM, and combine controls model hardware buffering and ordering behavior: timer fields, forward-combine-only bits, low/high read/write burst limits, reorder limits, chain/refill behavior, request accumulation thresholds/timeouts, and idle maximums.
- SDP fields configure arbitration between DRAM, GMI, and IO request paths, including weights, enable bits, burst timers, credits, tag reserves, VCC/VCD reserves, and request control knobs.
- RAS/error fields expose correctable/uncorrectable counter slices and injection controls. `MMEA2_EDC_CNT*` and `MMEA2_EDC_MODE/ERR_STATUS` are visible consumers in `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, where they feed RAS block/error tables.
- Address normalization and decode fields describe memory range validity, interleaving, base/limit addressing, legacy MMIO holes, fabric destinations, high-address offsets, channel/die/socket selection, bank masks, hash XOR controls, harvest forcing, CS enable/base/mask/config, and column/bank/row bit selection.

## Control Flow

There is no runtime control flow in this chunk. The only processing is C preprocessor substitution at compile time.

The practical downstream flow is:

1. MMHUB 9.4.1 driver code includes `mmhub_9_4_1_offset.h`, `mmhub_9_4_1_sh_mask.h`, and often `mmhub_9_4_1_default.h`.
2. Register access code selects an MMHUB register address from the offset header.
3. Field helper macros combine an input value with the matching `*_SHIFT` and `*_MASK` constants from this header.
4. Hardware state changes occur through MMIO reads/writes in the caller; this header only supplies field layout constants.

The only visible dependency on execution order is external: programming arbitration, address decode, EDC, and DSM fields must follow hardware sequencing rules not encoded in this generated header.

## State And Semantics

This chunk defines immutable compile-time constants. It does not allocate memory, declare objects, define structs, or maintain local state.

The semantic state modeled by these constants is hardware state:

- IO scheduling state: client grouping, combine flush timers, group burst limits, priority aging, queuing, fixed priority, urgency behavior, urgency masking, and quantum thresholds.
- SDP arbitration state: DRAM/GMI/final arbitration controls, priorities for DRAM/GMI/IO paths, credits, tag and VC reserve values, and request control.
- MMHUB RAS and diagnostic state: EDC counters for command/data/page/tag memories, EDC mode, error status, DSM error injection controls, latency sampling selection, perf counter selection/mode/results, and CGTT clock override/delay fields.
- MMEA3 memory routing state: DRAM/GMI arbitration and priority state, normalized address ranges, hole handling, non-power-of-two channel handling, address hash XOR fields, harvest force bits, and chip-select address decode geometry.

Many field families are structurally repeated. Examples include read/write variants of DRAM, GMI, and IO priority registers; `MAP0`/`MAP1` CID packing; DRAM versus GMI hash groups; primary versus secondary chip-select base address groups; and CS01 versus CS23 decode selectors. The repetition is part of the ABI: consumers must use the exact generated register prefix rather than treating similar groups as interchangeable.

## Dependencies

Direct compile-time dependencies are minimal: this file only requires C preprocessor support and its surrounding include guard.

Meaningful use depends on:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` for matching `mmMMEA2_*` and `mmMMEA3_*` register addresses and base-index definitions.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` for reset/default register values, such as defaults for registers visible in this slice.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which includes this header and uses visible `MMEA2_EDC_CNT*`, `MMEA2_ERR_STATUS`, `MMEA3_EDC_CNT*`, and `MMEA3_ERR_STATUS` field macros in RAS/error handling tables.
- SOC15 register helper macros, especially helpers that concatenate register and field names or apply masks/shifts to MMIO values.
- The generated ASIC register specification. The header contains numeric bit layouts but no semantic validation, value enumerations, or sequencing rules.

## Risks And Edge Cases

- The requested range starts mid-register: line 16558 is only the `CID15` mask from `MMEA2_IO_WR_CLI2GRP_MAP0`. The shifts and masks for CIDs 0-14 are in the previous chunk.
- The requested range ends mid-register: `MMEA3_ADDRDEC0_COL_SEL_LO_CS23` is incomplete here. Lines 18896-18907 include shifts for `COL0`-`COL7` and masks only through `COL3`; masks for `COL4`-`COL7` are in the next chunk.
- The `MMEA2_IO_RD_COMBINE_FLUSH` and `MMEA2_IO_WR_COMBINE_FLUSH` field at bit 16 is named `FORWARD_COMB_ONLY` in this header. Nearby generated MMHUB variants use a `COMB_MODE` field at the same position with a wider mask, so cross-version consumers must not assume identical field names or widths.
- High-bit masks such as `0x80000000L`, wide masks such as `0xFFFFFFFFL`, and full-upper masks such as `0xFFFFFFFEL` require unsigned register handling in callers. Signed intermediate values can misbehave when composing or comparing register fields.
- Several fields are control/status or write-one-action style by naming, including `CLEAR`, `CLEAR_ALL`, `CLEAR_ERROR_STATUS`, EDC/DSM injection controls, and clock override bits. Read/modify/write helpers must preserve unrelated bits and avoid accidentally triggering side effects.
- RAS counter fields are narrow packed counters, commonly two bits per memory/error source. Incorrect masks can silently attribute an error to the wrong memory block or severity.
- Address decode fields directly affect memory routing. Bad base, limit, mask, hash, channel, bank, chip-select, or column selector fields can route requests incorrectly or make memory ranges unreachable.
- The generated macro namespace is large and repetitive. Off-by-one mistakes in CID, group, bank, chip-select, or DRAM-versus-GMI prefixes compile cleanly but target a different hardware field.

## Unresolved Cross-Chunk References

- Previous chunk: completes `MMEA2_IO_WR_CLI2GRP_MAP0` before the visible `CID15` mask at the start of this range.
- Previous chunks likely contain earlier `MMEA2` DRAM/GMI/IO arbitration groups and earlier `MMEA2_EDC_CNT*` counterpart context for the full MMEA2 block.
- Next chunk: completes `MMEA3_ADDRDEC0_COL_SEL_LO_CS23` and continues the `MMEA3_ADDRDEC0` column/high-column/row/decode register families.
- Companion generated headers provide register offsets and defaults. This chunk alone cannot identify the MMIO address or reset value of any field.
- Hardware value meanings and programming order are not visible here. Field names imply behavior, but legal enumerations and sequencing constraints must be taken from the ASIC spec or from downstream driver code.
