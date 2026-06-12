# Chunk Research: chunk_b5654aec7503_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 11795-14149

## Scope

This chunk is a generated AMD MMHUB 1.7 register field mask/shift header segment. It contains C preprocessor definitions only: no functions, structs, enums, runtime branches, or executable statements. The visible API is the set of `#define` symbols that describe bit positions and bit masks for MMHUB EA/MMEA address-decode, arbitration, priority, performance-counter, EDC, DSM, clock-gating, error-status, and MMEA1 DRAM/GMI request-group registers.

The range contains 2,176 `#define` lines: 1,089 `__SHIFT` macros and 1,087 `_MASK` macros. The mismatch is caused by chunk boundaries: the first four lines are the tail of `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG`, and the final two lines are the beginning of `MMEA1_GMI_WR_CLI2GRP_MAP0`.

## APIs And Register Families

The macro namespace exported by this chunk is the API. Driver code can include this header and use symbols of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` when composing or decoding 32-bit register values. These definitions are paired with register-offset declarations in companion headers, most likely the corresponding `*_offset.h` file for MMHUB 1.7.

The chunk starts with the tail of `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG`, defining `LOG2_ADDR64K_SPACE0/1` fields, then defines the complete `MMEA0_ADDRNORMGMI_NP2_CHANNEL_CFG` fields for spaces 2 and 3. `MMEA0_ADDRDEC_BANK_CFG` and `MMEA0_ADDRDEC_MISC_CFG` describe DRAM/GMI bank masks, bank-group selection/interleaving, VCM enables, PCH/channel/chip-select/rank-mask fields, and related DRAM-versus-GMI variants.

The `MMEA0_ADDRDECDRAM_HARVEST_ENABLE` and `MMEA0_ADDRDECGMI_HARVEST_ENABLE` blocks define force-enable and forced-value bits for address bits B3 through B5. The following repeated `MMEA0_ADDRDEC0`, `MMEA0_ADDRDEC1`, and `MMEA0_ADDRDEC2` register families describe three address decoder instances. For each instance, the chunk includes base address fields for `CS0..CS3` and `SECCS0..SECCS3`, address masks for chip-select pairs, address geometry fields such as `NUM_BANK_GROUPS`, `NUM_RM`, row/column counts, `HI_COL_EN`, address selector fields for banks/rows/channels, column selector fields, and rank-map selectors with row-MSB inversion controls.

Near lines 12592-12605, the chunk includes empty/comment-only markers for `MMEA0_ADDRNORMDRAM_GLOBAL_CNTL` and `MMEA0_ADDRNORMGMI_GLOBAL_CNTL`, then field definitions for `MMEA0_ADDRNORM_MEGACONTROL_ADDR0/1` and DRAM/GMI address-high masking. These fields encode normalized address sizing/masking rather than arbitration policy.

The `MMEA0_IO_*` block defines IO client-to-group mapping and IO arbitration controls. `MMEA0_IO_RD_CLI2GRP_MAP0/1` and `MMEA0_IO_WR_CLI2GRP_MAP0/1` map client IDs 0-31 into 2-bit groups. Read/write combine-flush registers expose group timers and combine mode. IO priority registers define group aging rates, age/queue/fixed/urgency coefficients, urgency modes, per-client urgency masks for CIDs 0-31, and three quantized priority-threshold registers for read and write paths.

The `MMEA0_SDP_*` block defines final arbitration and credit policy across DRAM, GMI, and IO traffic. It includes DRAM/GMI SDP arbitration burst limits and early-switch controls, final burst limits and throttles, per-group priorities for DRAM/GMI/IO read and write groups, SDP tag/write/read response credits, tag reserves for VC0-VC7, VCC/VCD reserve pools, request pass/chain/block controls, and broader `MMEA0_MISC` policy bits for relative priority, early write return, link-manager behavior, and chip-select switching/favoring.

The performance, error-detection, diagnostics, and clock-control area includes `MMEA0_LATENCY_SAMPLING`, `MMEA0_PERFCOUNTER_LO/HI`, `MMEA0_PERFCOUNTER0_CFG`, `MMEA0_PERFCOUNTER1_CFG`, and `MMEA0_PERFCOUNTER_RSLT_CNTL`. The EDC/DSM blocks define counters for SEC/DED/SED events in DRAM, GMI, IO, read-return, write-return, command/data/page memories, plus control fields for SRAM initialization, single-shot and continuous test modes, error injection enables, delayed injection selection, injection delay, EDC mode, error status/interrupt behavior, clock-gating/stall/soft override fields, address-decoder channel selection, and always-on link-manager part-ack settings.

At line 13695 the chunk enters `addressBlock: mmhub_ea_mmeadec1`. The MMEA1 portion mirrors a subset of arbitration definitions for DRAM and GMI. It includes MMEA1 DRAM read/write client-to-group maps for CIDs 0-31, DRAM group-to-VC maps, lazy timer/threshold controls, CAM controls, page-burst mode, aging/queuing/fixed/urgency coefficients, priority quantization thresholds, and GMI read client-to-group maps for CIDs 0-31. The final two lines begin `MMEA1_GMI_WR_CLI2GRP_MAP0` but do not include the complete register definition.

## Control Flow

There is no runtime control flow. The declarative pattern is:

1. A comment names a register or address block.
2. One or more `__SHIFT` macros assign bit positions for fields in that register.
3. Matching `_MASK` macros define the bit masks used with those shifts.
4. Repeated hardware instances reuse the same layout under different prefixes, such as `MMEA0_ADDRDEC0/1/2`, read/write IO priority blocks, DRAM/GMI SDP priority blocks, and MMEA1 read/write priority blocks.

The closest thing to flow is the hardware-configuration sequence implied by consumers: select a register offset from a companion offset header, use these masks/shifts to update specific fields, and write the resulting value through AMDGPU MMIO/register helpers. This chunk does not contain the helpers or the ordering requirements.

## State

The chunk has no mutable C state. It encodes compile-time constants that describe mutable hardware state held in MMHUB registers. Important state represented by the bitfields includes:

- Address normalization and decode state for DRAM and GMI, including channel sizing, bank masks, bank group layout, chip-select base/mask pairs, row/column/bank/rank mapping, secondary chip selects, and harvest overrides.
- Client grouping and scheduling state for IO, DRAM, and GMI request paths, including 2-bit group IDs for CIDs, group-to-VC selection, priority aging, queuing, fixed priority, urgency mode, and quantization thresholds.
- SDP arbitration and credit state, including burst limits, read-only VC flags, error halt/event behavior, response credits, tag reserves, VCC/VCD reserves, request block levels, and chain overrides.
- Observability state for latency sampling and two performance counters, including selector ranges, modes, start/stop triggers, clear bits, and saturation behavior.
- Reliability and diagnostic state, including EDC counters/modes, DSM SRAM init/test/error-injection controls, error status and interrupt behavior, clock-gating overrides, and AON link-manager part-ack controls.

Because these symbols are global preprocessor names, incorrect values affect every translation unit that includes this header and can silently target the wrong hardware bit.

## Dependencies

This chunk depends on surrounding generated-header conventions:

- The include guard, generated-file metadata, and the beginning of `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG` are outside the requested line range.
- Companion MMHUB register offset headers provide register addresses. This `*_sh_mask.h` file only defines field positions and masks.
- AMDGPU register-update helpers or generated macros are expected to combine values with `FIELD << __SHIFT` and `_MASK`; no such helpers are defined here.
- Hardware semantic details such as reset values, access permissions, write-one-to-clear behavior, and sequencing rules are not represented in this chunk.
- The `MMEA1` address block starts in this range but continues into the next chunk, so consumers need later definitions for complete GMI write mapping and subsequent MMEA1 registers.

## Risks And Edge Cases

- The chunk starts mid-register at `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG`; the register comment and any prior fields are outside this range.
- The chunk ends after only two `MMEA1_GMI_WR_CLI2GRP_MAP0` shift definitions. The masks and remaining CID fields must be taken from the next chunk.
- Several comment-only register markers have no visible fields in this range, including `MMEA0_ADDRNORMDRAM_GLOBAL_CNTL`, `MMEA0_ADDRNORMGMI_GLOBAL_CNTL`, `MMEA0_DSM_CNTLB`, and `MMEA0_DSM_CNTL2B`. These may be intentionally empty generated registers, reserved placeholders, or definitions split elsewhere.
- Many fields intentionally use dense full-word layouts, such as CID masks for 32 clients and 8-bit threshold/quota packs. Off-by-one shifts or using a mask from the read variant with a write register may compile cleanly but modify the wrong bits.
- DRAM and GMI fields often have parallel names with different prefixes. Manual edits or generated-database drift could cross-wire DRAM/GMI settings without C type checking.
- Some macros have names ending in `_MASK_MASK`, such as `MMEA0_IO_RD_PRI_URGENCY_MASKING__CID0_MASK_MASK`. This is generated naming, not a typo: the field is named `CID0_MASK`, and the macro suffix adds `_MASK`.
- Fields using high bits such as `0x80000000L`, `0xE0000000L`, or `0xFFFFFFFFL` rely on consumers treating register values as unsigned-width bit patterns. Signed promotion mistakes in handwritten code can produce subtle bugs.
- Error-status, EDC, DSM, and clock-gating fields can have side effects on real hardware, but this header does not identify which bits are read-only, sticky, clear-on-write, or write-one-to-clear.

## Unresolved Cross-Chunk References

- Previous chunk: beginning of `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG`, the containing `addressBlock` metadata for `MMEA0`, and any file-level guard/generation comments.
- Next chunk: completion of `MMEA1_GMI_WR_CLI2GRP_MAP0` and the rest of the `mmhub_ea_mmeadec1` address block.
- Offset definitions for all registers named here, likely in the matching MMHUB 1.7 offset header.
- Call sites that program these fields, especially address decoder setup, memory-harvest programming, MMHUB arbitration tuning, EDC/DSM diagnostics, clock-gating control, and interrupt/error handling.
- Hardware documentation or generated register database entries for reset values, access attributes, legal field values, and ordering constraints.
