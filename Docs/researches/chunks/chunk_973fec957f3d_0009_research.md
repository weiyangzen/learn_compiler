# Chunk Research: chunk_973fec957f3d_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 18865-21217

## Scope

This chunk is a generated AMD MMHUB 1.7 register shift/mask header slice. It contains C preprocessor constants only: `#define` entries for register bit-field `__SHIFT` values and matching `_MASK` values, grouped by `//REGISTER_NAME` comments. There are no functions, structs, enums, inline helpers, branches, loops, or executable statements in this range.

The range starts inside the mask half of `MMEA2_IO_WR_PRI_URGENCY_MASKING`, after that register's comment and shift definitions. It then finishes the `MMEA2` control/status region and enters `// addressBlock: mmhub_ea_mmeadec3`, covering much of the `MMEA3` arbitration and address-normalization/decoder layout. The range ends after the complete `MMEA3_ADDRDEC2_BASE_ADDR_SECCS1` field pair; `MMEA3_ADDRDEC2_BASE_ADDR_SECCS2` starts in the following line outside this chunk.

## APIs and Register Surfaces

The API exposed here is the generated macro namespace consumed by AMDGPU MMHUB code:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This line range contains 2,176 `#define` directives: 1,073 visible shift macros and 1,103 visible mask macros. The imbalance is expected because the chunk begins inside `MMEA2_IO_WR_PRI_URGENCY_MASKING` masks.

Major register surfaces visible in this chunk:

- `MMEA2` IO priority and SDP arbitration: tail of IO write priority urgency masking for client IDs 2-31; IO read/write priority quantum thresholds for groups 0-3; SDP DRAM/GMI/final arbitration burst limits, early read/write switching, bank-state decoupling, read-only VC flags, error-event/halt-request controls, GMI stretch, and DRAM/GMI throttle bits.
- `MMEA2` priority, credits, reserves, and request policy: SDP DRAM/GMI/IO read/write group priority nibbles, tag limits, read/write response credits, tag reserve values for VC0-VC7, VCC/VCD reserve credit pools, distribute-pool bits, request pass/write/atomic overrides, chain overrides, inner domain mode, and read/write/atomic block levels.
- `MMEA2` miscellaneous control and monitoring: relative priority selectors, early write return enables for VC0-VC7, early SDP original data, link-manager dynamic/halt/reconnect/idle thresholds, chip-select preference/switch controls, latency sampler selectors, performance counter low/high/config/result-control fields, clock-gating timing/override controls, EDC mode, error status, request blocking, address-decoder channel selection, and always-on link-manager part-ack controls.
- `MMEA2` EDC and DSM fields: correctable/double/fatal-style count fields for DRAM, GMI, IO, return-tag, page, and MAM memories across `EDC_CNT`, `EDC_CNT2`, and `EDC_CNT3`; diagnostic/single-write irritator fields in `DSM_CNTL` and `DSM_CNTLA`; error-injection and injection-delay controls in `DSM_CNTL2` and `DSM_CNTL2A`. `MMEA2_DSM_CNTLB` and `MMEA2_DSM_CNTL2B` appear as comments with no field macros in this slice.
- `MMEA3` DRAM and GMI arbitration: client-ID-to-group maps for CID0-CID31, group-to-VC maps, lazy request accumulation delays/thresholds/timeouts/idle maximums, CAM depth/reorder/refill-chain controls, page burst limits, priority aging coefficients/rates, queuing and fixed priority thresholds, urgency thresholds/offsets, urgency masking for all CID bits on GMI read/write, and priority quantum threshold registers.
- `MMEA3` address normalization: base/limit registers for address ranges 0-3, offset registers for ranges 1 and 3, megabase/megalimit ranges 0-1, legacy MMIO hole enablement, interleave channel/die/socket/address selectors, destination fabric IDs, high address offsets, DRAM/GMI hole controls, and non-power-of-two channel configuration.
- `MMEA3` address decoder setup: bank masks and bank-group selection/interleave for DRAM and GMI, miscellaneous VCM/PCH/channel/chip-select/RM masks, DRAM/GMI harvest force-enable/value bits, decoder instance 0 and 1 base/mask/config/address-select/column-select/RM-select fields, and the beginning of decoder instance 2 base-address chip-select fields through `SECCS1`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated textual ordering:

1. Register comments name a hardware register.
2. One or more `__SHIFT` macros describe field bit positions.
3. Matching `_MASK` macros describe field bit masks.
4. Address-block comments, such as `mmhub_ea_mmeadec3`, mark register-database regions.

The implicit consuming flow is external: AMDGPU code includes this header with the matching offset header, uses token-pasting helper macros such as `SOC15_REG_FIELD(...)` or direct field names, shifts/masks values, then performs MMIO read/write or read-modify-write operations against the hardware register offsets. This file does not itself validate values or enforce register access semantics.

## State Model

This chunk models hardware register bit layout, not software-owned state.

- Arbitration state includes client-to-group membership, group-to-VC routing, burst limits, aging rates, urgency thresholds, fixed-priority thresholds, lazy accumulation policy, CAM depth and reorder limits, and per-client urgency masks.
- Request/credit state includes SDP tag and response credit limits, per-VC reserves, distribute-pool bits, request block levels, pass-through/chain override flags, and request-blocked status bits.
- Error and diagnostic state includes EDC counters, error status flags, fatal interrupt controls, data parity flags, FUE/FED behavior, DSM irritator data, single-write enables, error-injection enables, select-inject-delay controls, and global injection delay fields.
- Monitoring state includes latency sampler route/type/VC fields and performance counter selectors, trigger values, enable/clear bits, saturation stop, and counter result fields.
- Address state includes normalized base/limit/offset windows, fabric destination IDs, legacy MMIO holes, DRAM/GMI hole offsets, interleave geometry, NP2 channel size fields, bank and rank-mask selectors, harvest forcing bits, chip-select enable/base/mask fields, column bit selectors, row mapping, bank mapping, channel bit selectors, and RM/invert-row-MSB selectors.

## Dependencies

Direct dependencies are preprocessor-level only:

- Consumers need the companion generated MMHUB offset/register headers to pair these field masks with register addresses such as `mmMMEA2_EDC_CNT` or `mmMMEA3_*`.
- AMDGPU helper macros such as `SOC15_REG_FIELD`, register-entry tables, and MMIO helpers depend on exact macro spelling. The field macros here are often accessed through token pasting rather than direct textual references.
- In-tree consumers visible by search include `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which uses `MMEA2_EDC_CNT`, `MMEA2_EDC_CNT2`, `MMEA2_EDC_CNT3`, and related fields for MMHUB RAS/error reporting tables, and `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`, which references MMEA2/MMEA3 RAS status registers adjacent to this namespace.
- Runtime meaning depends on the MMHUB 1.7 hardware register database and the AMDGPU code that knows whether each register is read-only status, write-one-to-clear, write-triggered command, or safe for read-modify-write.

## Risks and Edge Cases

- The first visible lines are masks for `MMEA2_IO_WR_PRI_URGENCY_MASKING__CID2_MASK_MASK` through `CID31`; the register comment, shifts, and `CID0`/`CID1` masks are in the previous chunk. Chunk-local validators must not flag these as standalone orphan masks.
- Several field names naturally include `MASK`, producing macro names such as `*_CID2_MASK_MASK` and `*_ADDR_MASK_MASK`. This is generated from hardware field names and should not be normalized.
- `MMEA2_DSM_CNTLB` and `MMEA2_DSM_CNTL2B` comments appear without local field macros. They may represent empty/reserved generated register entries rather than a missing parse.
- EDC, DSM, error-status, clear-status, request-blocking, clock-gating override, and address-decoder fields can materially affect hardware behavior when written. A mask being defined here does not imply the field is safe to write without the register access contract.
- Address normalization/decoder fields use many repeated CS/SECCS, CS01/CS23, decoder-instance, column, row, bank, RM, and channel-bit patterns. Manual edits are high risk because off-by-one errors can silently corrupt address routing.
- Many fields are packed at non-byte widths, for example 2-bit CID group fields, 3-bit VC and aging fields, 5-bit channel masks, and high address fields beginning at bit 12. Consumers must mask before shifting and preserve unrelated bits on read-modify-write paths.
- This file is generated. Hand changes to names or values can break token-paste consumers even if nearby numeric patterns look obvious.

## Unresolved Cross-Chunk References

- `MMEA2_IO_WR_PRI_URGENCY_MASKING` begins before line 18865. Its register comment, all shift definitions, and the `CID0`/`CID1` mask definitions are in the previous chunk.
- Earlier `MMEA2` arbitration and address-block context, including the matching `MMEA2_IO_RD_PRI_URGENCY_MASKING` block, is outside this line range.
- `mmhub_ea_mmeadec3` continues after line 21217 with `MMEA3_ADDRDEC2_BASE_ADDR_SECCS2`, `SECCS3`, decoder 2 masks/config/selectors, and likely further MMEA3 decoder/register surfaces.
- Register offsets, base indices, reset values, and defaults are not present in this `*_sh_mask.h` chunk. They must be resolved from companion generated MMHUB headers.
- Runtime control sequences for MMHUB arbitration tuning, RAS/EDC collection, DSM injection, request blocking, clock gating, and address-decoder programming live in AMDGPU source files and cannot be proven from this macro-only slice alone.
