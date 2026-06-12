# Chunk Research: chunk_33582e97f327_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 37921-40286

## Scope

This chunk is a generated AMD MMHUB 9.4.1 register shift/mask header segment. It contains only C preprocessor constants: no functions, structs, variables, executable statements, loops, branches, or direct MMIO access.

The range starts inside the `MMEA6_SDP_VCD_RESERVE0` register, after the first field shift definition, and continues through the end of the `MMEA6` block. It then begins address block `mmhub_ea_mmeadec7` and covers most of the `MMEA7` client grouping, arbitration, priority, address normalization, address hashing, and address decode macro surface. The chunk ends inside `MMEA7_ADDRDEC2_RM_SEL_CS23`, before the mask definitions for that register.

## API Surface

The exported API is the generated macro namespace consumed by AMDGPU MMHUB register programming code:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk defines 2,171 visible field macros: 415 under `MMEA6_*` and 1,756 under `MMEA7_*`.

The visible `MMEA6` surface includes:

- SDP VCD reserve and request-control fields for virtual-channel credits, pool distribution, posted-write override behavior, chain override selection for DRAM/GMI, and inner-domain mode.
- Miscellaneous MMEA6 arbitration controls for DRAM/GMI/IO relative priority, early write return per VC0-VC7, link manager dynamic/threshold/delay/idle settings, midchain/last chip-select preference, and write-to-read chip-select switching.
- Latency sampling selectors for DRAM/GMI/IO, read/write/atomic traffic classes, and VC masks for two samplers.
- Performance counter low/high values, compare value, per-counter configuration, result control, trigger selection, enable, clear, and stop-on-saturate fields.
- EDC count, mode, status, and extra count fields for command/data/page/tag memory SEC/DED/SED tracking across DRAM, GMI, IO, MAM, read-return, and write-return paths.
- DSM controls for irritator data, single-write selection, error injection enables, injection delay selection, and global injection delay across the same memory/path families.
- Clock-gating/test controls in `MMEA6_CGTT_CLK_CTRL`, miscellaneous swap/burst/priority fields in `MMEA6_MISC2`, and channel start/end selection in `MMEA6_ADDRDEC_SELECT`.

The `MMEA7` address-block surface includes:

- DRAM and GMI read/write client-to-group maps for CID0-CID31, with two-bit group fields split across MAP0 and MAP1.
- DRAM and GMI group-to-VC maps for four groups, lazy request accumulation controls, read/write CAM depth and reorder limits, page-burst limits, and priority policy registers for age, queuing, fixed, urgency, and quantized priority levels.
- GMI read/write priority urgency masking with per-CID bit masks for CID0-CID31.
- Address normalization ranges `ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, matching limit registers, odd offset registers, DRAM/GMI hole controls, and non-power-of-two channel configuration.
- Address-decode bank/misc configuration, DRAM and GMI address hash selectors for BANK0-BANK5, pseudo-channel fields, chip-select fields, and harvest enable controls.
- Address-decoder instances `ADDRDEC0`, `ADDRDEC1`, and the beginning of `ADDRDEC2`, each exposing base addresses for CS0-CS3 and SECCS0-SECCS3, address masks, address configuration for CS01/CS23, bank/row/column selectors, bank5 selectors, and rank-management selectors.

## Control Flow

There is no software control flow in this chunk. Runtime behavior is implied by driver code that combines these macros with matching register offset macros from `mmhub_9_4_1_offset.h`.

The typical consuming flow is:

1. Select an `mmMMEA6_*` or `mmMMEA7_*` register offset and base index from the companion offset header.
2. Use the matching `__SHIFT` and `_MASK` constants from this header to pack, clear, or extract a field value.
3. Read, write, or read-modify-write the 32-bit MMIO register through AMDGPU register helper macros.
4. Preserve unrelated fields in the same register unless the hardware programming sequence explicitly requires a full-register write.

The register groups imply hardware sequencing outside this file. Examples include configuring client/group/VC maps before enabling a traffic policy, setting CAM depth/reorder/lazy accumulation before relying on arbitration behavior, programming normalized address ranges before address decode/hash fields, and using EDC/DSM/error-status fields only in hardware diagnostic or recovery flows.

## State And Side Effects

The macros themselves create no runtime state and perform no reads or writes. They are compile-time constants for 32-bit hardware register bit positions and masks.

When consumed by driver code, the fields represent MMHUB EA state in these areas:

- Virtual-channel credit reservation and request passing behavior for MMEA6 SDP traffic.
- Arbitration policy for DRAM, GMI, and IO traffic, including relative priority, aging, queuing, fixed-priority coefficients, urgency coefficients, urgency masks, page burst limits, CAM depth, reorder limits, and lazy request accumulation.
- Performance counter state and result controls, including counter values, compare values, selection ranges, counter modes, triggers, enable, clear, and saturation handling.
- EDC diagnostic state, including SEC/DED/SED counters, propagation/counting modes, bypass, clear/error status, busy-on-error, and FUE flags.
- DSM and error-injection state for SRAM-like internal memories used by command, data, page, MAM, return-tag, DRAM, GMI, and IO paths.
- Clock gating and low-power override state for MMEA6.
- Address normalization, address hole handling, non-power-of-two channel mapping, address hashing, harvest enable, chip-select base/mask/configuration, bank/row/column bit selection, and rank-management selection for MMEA7 address decoding.

Several fields are status, count, clear, enable, override, or error-injection fields. Their read/write permissions, write-one-to-clear behavior, reset values, and legal enumerations are not encoded in this shift/mask header.

## Dependencies

This header segment depends on the matching MMHUB 9.4.1 offset header for actual register addresses and base indexes. For example, `mmMMEA6_SDP_REQ_CNTL`, `mmMMEA6_MISC`, `mmMMEA7_ADDRDEC2_BASE_ADDR_CS0`, and later global control offsets are defined in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`.

Runtime consumers are AMDGPU MMHUB and memory-management code paths that include generated ASIC register headers and use register helper macros to compose field values. This chunk supplies only field layout; it does not supply register accessors, hardware initialization order, reset values, address-decoder topology decisions, or policy choices.

The semantic source of truth is the hardware register database that generated this file. That database or hardware documentation is required for legal field values, reserved-bit handling, access types, reset defaults, timing rules, and interactions between DRAM/GMI address normalization, hashing, harvesting, and chip-select decoding.

## Risks And Invariants

- Boundary incompleteness: the chunk starts after `MMEA6_SDP_VCD_RESERVE0__VC0_CREDITS__SHIFT` and ends before the `MMEA7_ADDRDEC2_RM_SEL_CS23` mask definitions.
- Shift/mask pairs must stay aligned by exact register and field name. A mismatched shift from one register and mask from another can silently corrupt MMIO programming.
- The repeated `MMEA7_DRAM_*` and `MMEA7_GMI_*` patterns are intentional but not interchangeable. DRAM and GMI have similar register layouts for client maps and priority policy, while address normalization/hash/decode fields have separate DRAM/GMI meanings.
- The repeated `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` layouts are instance-specific. Mechanical edits must preserve decoder instance numbers, CS/SECCS numbering, and CS01/CS23 grouping.
- Many registers pack multiple fields into one 32-bit word. Consumers changing a single field must preserve adjacent fields and reserved bits unless hardware documentation says otherwise.
- Masks using the high bit or full upper ranges, such as `0x80000000L`, `0xC0000000L`, `0xFC000000L`, and `0xFFFFFFFEL`, rely on unsigned 32-bit register semantics. Callers should avoid signedness and widening mistakes when composing values.
- Count, status, clear, busy, FUE, error-injection, and override fields can affect diagnostics or fault handling. The header does not identify destructive, self-clearing, read-only, or write-one-to-clear behavior.
- Address decode and hash fields are high risk because small bitfield errors can remap memory, select the wrong chip select, alter row/bank/column extraction, or interact badly with harvest and NP2 channel configuration.
- Generator spelling is part of the API. Names such as `FAVOUR_*`, `QUEUING_*`, `SECCS*`, and `ADDRDECDRAM/ADDRDECGMI` should not be renamed without updating all consumers.

## Unresolved Cross-Chunk References

- The previous chunk is required for the beginning of `MMEA6_SDP_VCD_RESERVE0`, especially `VC0_CREDITS__SHIFT`.
- The next chunk is required for the remaining `MMEA7_ADDRDEC2_RM_SEL_CS23` mask definitions and later `MMEA7_ADDRDEC2_RM_SEL_SECCS*`, address-normalization global controls, IO client grouping, and any following MMEA7 registers.
- The companion `mmhub_9_4_1_offset.h` file is required to map these shift/mask macros to concrete MMIO offsets and base indexes.
- Driver call sites are required to determine which fields are actively programmed during normal boot, memory topology setup, power management, performance monitoring, diagnostics, or error injection.
- Hardware documentation or the register generator database is required for legal values, reset values, polling requirements, access permissions, reserved-bit policy, and cross-register ordering rules.
