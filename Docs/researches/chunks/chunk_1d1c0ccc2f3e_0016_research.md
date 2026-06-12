# Chunk Research: chunk_1d1c0ccc2f3e_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 35554-37920

## Scope

This chunk is a generated-style C preprocessor slice from the AMD MMHUB 9.4.1 shift/mask register header. It contains register field metadata only: comment headings and `#define` constants. There are no functions, structs, enums, storage definitions, includes, include-guard boundaries, or executable statements in this range.

The range contains 2,168 macro definitions: 1,083 `__SHIFT` constants and 1,085 `_MASK` constants. The imbalance is caused by chunk boundaries: the chunk starts inside `MMEA6_DRAM_PAGE_BURST`, after earlier fields from that register, and ends immediately after the first `MMEA6_SDP_VCD_RESERVE0` shift field before its masks and remaining fields appear.

## APIs And Register Macro Surface

The public API surface is the standard AMD generated register-field contract:

- `REGISTER__FIELD__SHIFT` gives a bit offset within a hardware register.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask, usually as an `L`-suffixed hexadecimal constant.
- Exact macro spelling is part of the API because AMDGPU register helpers commonly token-paste register and field names into these symbols.

The visible register families are all under the `MMEA6` prefix, describing the sixth memory-management engine arbiter/address-decoder instance. Major groups in this chunk:

- DRAM QoS tail: completion of `MMEA6_DRAM_PAGE_BURST`, then read/write priority aging, queuing, fixed-priority, urgency, and quantized-priority threshold fields.
- GMI request routing and QoS: read/write client-to-group maps for CID0-CID31, group-to-VC maps, lazy thresholds, CAM controls, page burst limits, aging/queuing/fixed/urgency/quantized priority fields, and per-CID urgency masking for reads and writes.
- Address normalization: `MMEA6_ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, matching limit registers, odd-index offset registers, DRAM/GMI hole controls, non-power-of-two channel config, and DRAM/GMI global enable/control fields.
- Address decoder shared config: bank config, miscellaneous channel/bank/hash controls, DRAM/GMI address hash selections for bank, pseudo-channel, and chip-select fields, plus DRAM/GMI harvest enable fields.
- Three repeated address decoder instances, `MMEA6_ADDRDEC0`, `MMEA6_ADDRDEC1`, and `MMEA6_ADDRDEC2`: base addresses for CS0-CS3 and SECCS0-SECCS3, address masks for CS01/CS23 and secondary CS pairs, address configs, address selectors, column selectors, and row/memory selectors.
- IO request routing and QoS: read/write client-to-group maps, combine-flush control, group burst control, aging/queuing/fixed/urgency/urgency-masking fields, and quantized priority thresholds.
- SDP arbitration and credit state: DRAM/GMI/final arbiter controls, DRAM/GMI/IO priority fields, tag/response credits, tag reservations for VC0-VC7, and VCC credit reservations. The chunk only begins `MMEA6_SDP_VCD_RESERVE0`.

## Control Flow

There is no local runtime control flow. The file does not branch, loop, call functions, or perform MMIO. Its constants influence behavior only when included by AMDGPU MMHUB code that combines matching register offsets with these shift/mask definitions.

The hardware flows implied by the field names include:

- Mapping read/write clients into priority groups and virtual channels for DRAM, GMI, and IO paths.
- Applying arbitration policy through aging rates, age coefficients, queuing coefficients, fixed coefficients, urgency coefficients/modes, quantized priority thresholds, page/group burst limits, and per-CID urgency masks.
- Normalizing and decoding memory addresses into base/limit windows, offsets, channel/bank/chip-select/hash selections, harvested resources, and decoder instance selectors.
- Controlling IO combine flush behavior and SDP arbitration, priority, tag, credit, and virtual-channel reserve policy.

Actual programming order, locking, polling, reset sequencing, legal values, and side-effect semantics are outside this header.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. Its state effect is contractual: it defines how 32-bit MMHUB 9.4.1 register values are packed for MMEA6.

Consumer writes using these macros can affect hardware routing and scheduling state for DRAM, GMI, IO, address normalization, address decoding, and SDP arbitration. Consumer reads can decode client maps, priority policy, address window/hash/harvest configuration, combine-flush status/control fields, and credit/reserve state.

Dense repeated layouts are common:

- CID maps use 2-bit fields for CID0-CID31 across `MAP0` and `MAP1`.
- Urgency masking registers expose one bit per CID for all 32 clients.
- Priority coefficient registers typically use four group fields.
- Address decoder instances repeat the same CS01/CS23 and SECCS01/SECCS23 layouts across `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2`.

## Dependencies

- The matching offset/base-index definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`; this chunk supplies bit positions and masks but not absolute MMIO addresses.
- Runtime consumers depend on AMDGPU SOC15/MMIO helper conventions such as token-pasted register and field names. These helpers are outside this chunk.
- The semantic source of truth is AMD's generated ASIC register database or hardware documentation. This chunk does not provide reset defaults, access type, legal enumerated values, reserved-bit policy, or write-one-to-clear behavior.
- Neighboring chunks are needed for complete register groups at both boundaries and for the rest of the MMHUB 9.4.1 MMEA6 register block.
- Similar `MMEA*` families in sibling MMHUB headers are useful for comparison, but this 9.4.1 `MMEA6` field map must remain ASIC-specific.

## Risks And Invariants

- Numeric fidelity is the critical invariant. An incorrect shift or mask compiles cleanly but can program or decode the wrong hardware bit.
- Macro names are API. Renaming or changing double-underscore separator structure can break token-pasting users even when values are unchanged.
- Shift/mask pairing must be preserved. This chunk has visible imbalance only because of chunk boundaries, not because the generated file generally omits pairs.
- Repeated decoder and QoS layouts are easy to corrupt with off-by-one generation or copy mistakes. A misplaced `CIDn`, `GROUPn`, `CSnn`, `BANKn`, `ROWn`, or `COLn` field can silently redirect traffic or alter arbitration.
- High-bit masks such as `0x80000000L` and full-byte masks such as `0xFF000000L` are intentional. Consumers should use the established AMD register helpers rather than assuming signed-safe plain integer behavior or single-bit fields.
- Fields named `MASKING`, `MASK`, `FLUSH`, `HARVEST_ENABLE`, `GLOBAL_CNTL`, `DISTRIBUTE_POOL`, `ERREVENT_ON_ERROR`, or `HALTREQ_ON_ERROR` may control hardware policy or reporting behavior. The header exposes bit positions only and cannot confirm side effects.
- Address normalization and decode fields affect memory routing. Mixing these macros with offsets from another ASIC generation or another MMEA instance can produce valid C with invalid hardware behavior.

## Unresolved Cross-Chunk References

- Lines before 35554 contain the start of `MMEA6_DRAM_PAGE_BURST`, including its comment heading and earlier shift fields. This chunk only includes `WR_LIMIT_HI__SHIFT` and the four masks.
- Lines after 37920 continue `MMEA6_SDP_VCD_RESERVE0`, including the remaining VCD reserve shifts and masks.
- Absolute register addresses, base indices, and instance wiring must be resolved from the matching MMHUB 9.4.1 offset header and any register-list initializers.
- Runtime code that programs MMEA6 QoS, address decode, IO combine flush, and SDP credit/reserve policy is outside this slice, so control-flow behavior is inferred from macro names and AMD register-header conventions.
- Reset values, legal field encodings, reserved-bit requirements, and access-side effects require generated default/access metadata or hardware documentation not present in this chunk.
