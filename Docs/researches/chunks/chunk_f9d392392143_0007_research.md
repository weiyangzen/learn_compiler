# Chunk Research: chunk_f9d392392143_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`  
Line range: 14150-16503

## Scope

This chunk is part of AMDGPU's generated MMHUB 1.7 register bitfield header. It contains preprocessor constants for `MMEA1_*` register fields: each hardware register field is exposed as a `__SHIFT` macro and a matching `_MASK` macro. The chunk starts mid-register in `MMEA1_GMI_WR_CLI2GRP_MAP0` and continues through GMI arbitration, address normalization/decoding, IO arbitration, SDP arbitration/credits, miscellaneous MMEA1 controls, latency/performance counters, EDC counters, and DSM/error-injection controls, ending at `MMEA1_DSM_CNTL2`.

There are no C functions, structs, enums, or runtime statements in this range. The public API surface is entirely macro names and integer constants used by MMHUB programming code to compose or decode 32-bit register values.

## APIs Exposed

The visible macros cover these major register families:

- GMI request grouping and arbitration: `MMEA1_GMI_WR_CLI2GRP_MAP0/1`, `MMEA1_GMI_RD/WR_GRP2VC_MAP`, `MMEA1_GMI_RD/WR_LAZY`, `MMEA1_GMI_RD/WR_CAM_CNTL`, `MMEA1_GMI_PAGE_BURST`, `MMEA1_GMI_RD/WR_PRI_*`, and GMI urgency masking.
- Address normalization and address decode: `MMEA1_ADDRNORM_*`, `MMEA1_ADDRNORMDRAM/GMI_*`, `MMEA1_ADDRDEC_BANK_CFG`, `MMEA1_ADDRDEC_MISC_CFG`, `MMEA1_ADDRDECDRAM/GMI_HARVEST_ENABLE`, and repeated `MMEA1_ADDRDEC0/1/2_*` chip-select, row/column/bank, rank-multiplier, and secondary-chip-select selectors.
- IO arbitration and grouping: `MMEA1_IO_RD/WR_CLI2GRP_MAP0/1`, combine flush controls, group burst limits, priority aging/queuing/fixed/urgency controls, urgency masks, and quantum priority thresholds.
- SDP controls: `MMEA1_SDP_ARB_DRAM`, `MMEA1_SDP_ARB_GMI`, `MMEA1_SDP_ARB_FINAL`, DRAM/GMI/IO priority maps, tag and virtual-channel credit reserves, and `MMEA1_SDP_REQ_CNTL`.
- Diagnostics and counters: `MMEA1_MISC`, `MMEA1_LATENCY_SAMPLING`, `MMEA1_PERFCOUNTER_LO/HI`, `MMEA1_PERFCOUNTER0/1_CFG`, `MMEA1_PERFCOUNTER_RSLT_CNTL`, `MMEA1_EDC_CNT`, and `MMEA1_EDC_CNT2`.
- DSM/error injection: `MMEA1_DSM_CNTL`, `MMEA1_DSM_CNTLA`, an empty `MMEA1_DSM_CNTLB` marker, and `MMEA1_DSM_CNTL2`.

Common API patterns:

- Per-field shifts use names like `MMEA1_SDP_ARB_FINAL__GMI_BURST_LIMIT__SHIFT`.
- Per-field masks use names like `MMEA1_SDP_ARB_FINAL__GMI_BURST_LIMIT_MASK`.
- Packed repeated fields are laid out at regular bit intervals, for example 2-bit client group fields for client IDs, 3-bit virtual-channel/group priority fields, 4-bit priority fields, 6-bit credit fields, 8-bit thresholds, and full 32-bit one-bit-per-client urgency masks.

## Control Flow

There is no executable control flow in this chunk. At compile time, the C preprocessor makes these constants available to files including `mmhub_1_7_sh_mask.h`. Runtime behavior is controlled by external code that combines these masks and shifts with register read/modify/write helpers.

The implicit data flow is:

1. A consumer selects a `regMMEA1_*` offset from the paired `mmhub_1_7_offset.h` header.
2. It composes a field value with the corresponding `MMEA1_*__FIELD__SHIFT` and `MMEA1_*__FIELD_MASK` macros.
3. It writes the resulting 32-bit value to MMHUB hardware, or reads a register and extracts fields with the same constants.

## State

This chunk defines no storage and mutates no software state. The state represented by the macros is MMHUB hardware register state:

- GMI and IO client-to-group maps assign request client IDs to arbitration groups.
- Group-to-VC, priority, aging, queuing, urgency, lazy accumulation, CAM, burst, and quantum fields influence request scheduling and fairness.
- Address normalization/decode fields describe address ranges, interleave settings, hole offsets, channel/chip-select/rank/bank/row/column selection, harvest forcing, and DRAM/GMI split behavior.
- SDP fields control final arbitration, read-only virtual-channel marking, throttling, error behavior, request chaining/pass-PW overrides, and credit reservation.
- Counter and diagnostic fields select latency samplers, performance events, result control, EDC count fields, DSM irritator data, single-write enables, error injection enables, and injection delay.

The values are all compile-time constants with `L`-suffixed masks, generally intended for 32-bit register words.

## Dependencies

This header is guarded by `_mmhub_1_7_SH_MASK_HEADER` outside this range and is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c`. The chunk depends on surrounding generated register headers and AMDGPU register-access conventions:

- `mmhub_1_7_offset.h` provides the matching `regMMEA1_*` register offsets and base index macros.
- Driver code typically uses AMDGPU register helpers and field macros outside this header to apply these `SHIFT` and `MASK` values.
- Adjacent chunks in this same file define earlier and later MMHUB bitfields, including the beginning of the register block that is already in progress at line 14150.

No Linux kernel APIs are called directly in this chunk.

## Risks

- The chunk begins inside `MMEA1_GMI_WR_CLI2GRP_MAP0`; `CID0_GROUP` and `CID1_GROUP` shifts are outside this range, while their masks are visible. A merged report must recover the complete register definition from the previous chunk.
- The line `//MMEA1_DSM_CNTLB` has no visible field macros before `MMEA1_DSM_CNTL2`; this may be an intentionally empty generated marker or fields may be defined in an adjacent/generated companion block. Consumers should not assume usable `MMEA1_DSM_CNTLB__*` macros from this range.
- These constants must match hardware documentation and the paired offset/default headers exactly. A wrong shift or mask would silently program the wrong bits in MMHUB registers.
- Many registers have nearly identical DRAM/GMI, RD/WR, IO/GMI, and ADDRDEC0/1/2 patterns. Copy/paste or script-generation errors are hard to detect visually because names differ by small tokens while masks remain similar.
- Several fields occupy high bits, including masks such as `0x80000000L` and `0xFC000000L`; signedness assumptions in consumers can matter if values are stored in signed types.
- Address decode and normalization fields control memory routing and interleave behavior. Misprogramming these fields can cause incorrect memory addressing, routing to the wrong fabric ID, or broken harvested-part configurations.
- Diagnostic and DSM fields expose error counting/injection controls. Accidental writes to injection enable or DSM single-write fields could alter reliability-test behavior or trigger fault paths.

## Unresolved Cross-Chunk References

- The complete `MMEA1_GMI_WR_CLI2GRP_MAP0` definition starts before line 14150.
- The matching register offsets and base indices are in `mmhub_1_7_offset.h`, not in this chunk.
- Register defaults, reset values, and hardware semantic descriptions are not present in this `sh_mask` header.
- The consumer code that decides when and how to program these fields is outside the line range, primarily in MMHUB driver implementation files such as `mmhub_v1_7.c`.
- Any later `MMEA1_DSM_CNTL2A`, `MMEA1_DSM_CNTL2B`, or subsequent DSM-related field definitions are outside this chunk.
