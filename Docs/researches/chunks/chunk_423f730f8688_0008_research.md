# Chunk Research: chunk_423f730f8688_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 16504-18864

## Scope

This chunk is a generated-style C preprocessor slice from the AMD MMHUB 1.7 shift/mask register header. It contains register field metadata only: comments and `#define` constants, with no functions, structs, enums, includes, executable statements, or include-guard boundaries visible in this range.

The range defines 2,174 macros: 1,102 `__SHIFT` constants and 1,072 `_MASK` constants. The imbalance is because the chunk ends mid-register in `MMEA2_IO_WR_PRI_URGENCY_MASKING`, after all 32 shift constants and only the first two mask constants. The standard API pattern is `REGISTER__FIELD__SHIFT` for a low bit position and `REGISTER__FIELD_MASK` for the corresponding bit mask.

## APIs And Data Defined

The first part completes late `MMEA1` memory-management engine arbiter fields:

- `MMEA1_DSM_CNTL2A` error injection fields for DRAM read/write page memory, IO read/write command/data memory, and GMI read/write page memory.
- `MMEA1_CGTT_CLK_CTRL` clock-gating timing and override fields, including on delay, off hysteresis, spare fields, low-power state override, and soft/stall overrides for write/read/return/register paths.
- `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, and `MMEA1_EDC_CNT3` fields for error-detection behavior, fatal/error status reporting, interrupt controls, and DED count fields for page/command memory blocks.
- `MMEA1_MISC2`, `MMEA1_ADDRDEC_SELECT`, and `MMEA1_MISC_AON` fields for arbitration swap/priority controls, request blocking state, address-decoder channel selection, and always-on link-manager acknowledgement timing.

Most of the chunk is the `mmhub_ea_mmeadec2` address block for `MMEA2`. It defines field layouts for the second MMEA address decoder and its DRAM, GMI, and IO routing/priority controls:

- DRAM and GMI client-to-group maps: `MMEA2_DRAM_RD_CLI2GRP_MAP0/1`, `MMEA2_DRAM_WR_CLI2GRP_MAP0/1`, `MMEA2_GMI_RD_CLI2GRP_MAP0/1`, and `MMEA2_GMI_WR_CLI2GRP_MAP0/1`. Each maps 32 client IDs into 2-bit group values across two 32-bit registers.
- DRAM and GMI group-to-virtual-channel maps, lazy thresholds, CAM controls, page-burst sizes, aging coefficients, queuing coefficients, fixed coefficients, urgency coefficients/modes, quantized priority thresholds, and GMI urgency masking per CID.
- Address normalization registers: base, limit, offset, mega-base, mega-limit, mega-control, DRAM/GMI hole controls, non-power-of-two channel configuration, and masking controls.
- Address decoder configuration: bank/misc config, DRAM/GMI harvest enables, and three repeated decoder instances `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2`.
- Per-decoder chip-select fields for base addresses, address masks, address configs, address selectors, column selectors, and row/memory selectors for CS01, CS23, SECCS01, and SECCS23.
- IO-side client maps, read/write combine-flush controls, group burst controls, priority aging, queuing, fixed priority, urgency, and per-CID urgency masking.

The repeated macro families are part of the exported API. Consumers may rely on exact names such as `MMEA2_ADDRDEC1_COL_SEL_LO_CS23__COL2__SHIFT` or token-pasted forms produced by register helper macros, so suffixes like `RD` vs `WR`, `DRAM` vs `GMI` vs `IO`, and decoder instance numbers are semantically significant.

## Control Flow

There is no local runtime control flow. The file does not branch, loop, call functions, or access memory. Its constants influence control flow only indirectly when compiled into MMHUB programming and diagnostics code.

Typical consuming flow is:

1. A MMHUB implementation includes `mmhub_1_7_offset.h` for register addresses and `mmhub_1_7_sh_mask.h` for field definitions.
2. Register helper macros such as `SOC15_REG_FIELD`, `REG_SET_FIELD`, or equivalent mask/shift helpers token-paste a register and field name into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
3. Driver code reads, writes, decodes, or reports hardware MMIO register state using the paired offset and field metadata.

The visible chunk primarily describes hardware state used by memory fabric routing, arbitration, priority scheduling, address normalization, address decoding, and RAS/error reporting. Those behaviors are implemented by hardware and by driver users outside this header.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its state impact is contractual: it describes how 32-bit MMHUB register values are packed.

The hardware state represented by these definitions includes:

- Error injection and error reporting state for `MMEA1_DSM_CNTL2A`, `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, and `MMEA1_EDC_CNT3`.
- Clock gating and power-management override state in `MMEA1_CGTT_CLK_CTRL`.
- Request routing and QoS state for MMEA2 DRAM/GMI/IO clients, including 2-bit CID-to-group fields, group-to-VC mapping, lazy scheduling thresholds, CAM counters, burst limits, aging, queuing, fixed priority, urgency, and quantized priority thresholds.
- Address normalization and decode state that maps incoming addresses onto channels, chip selects, banks, rows, columns, masks, and harvested resources.
- Request blocking, address-decoder selection, hole handling, non-power-of-two channel handling, and per-CID urgency masking.

Incorrect values in this header would not corrupt local process memory, but they can make downstream code program or decode the wrong hardware bits. For this chunk, that could affect memory routing, request priority, address decoding, RAS accounting, or fatal-error interrupt behavior.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes both `mmhub/mmhub_1_7_offset.h` and `mmhub/mmhub_1_7_sh_mask.h`. In the visible consumer search, it uses token-pasted field macros through `SOC15_REG_FIELD`, especially for MMEA EDC and status reporting tables.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h` supplies the matching `regMMEA*` register-address and base-index constants. This chunk only supplies bit positions and masks.
- SOC15 register helper macros from the AMDGPU common code are required to turn these field definitions into read/write or decode expressions. The helper contract depends on exact macro spelling.
- Default-value headers for nearby MMHUB generations show corresponding reset/default constants for many of these register names, but defaults are not defined in this chunk.
- Sibling MMHUB shift/mask headers, such as `mmhub_9_1_sh_mask.h`, `mmhub_9_4_1_sh_mask.h`, and `mmhub_1_8_0` era files, contain similar MMEA register families. Those similarities are useful for comparison only; the MMHUB 1.7 field map must remain hardware-specific.

## Risks And Invariants

- Numeric fidelity is the critical invariant. A one-bit error in a shift or mask can silently set, clear, or decode an adjacent hardware field.
- Macro names are API. Renaming a register or field macro can break token-pasting users even if the numeric value is unchanged.
- Pairing with the offset header is mandatory. These macros do not identify absolute MMIO addresses, and using them with a register address from another ASIC generation can produce valid C that programs the wrong hardware contract.
- Repeated blocks must stay aligned across instances. `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` use nearly identical base/mask/config/select/column/row selector layouts; copy/paste or generation drift could compile cleanly while changing only one decoder instance.
- CID maps and urgency masks are dense 32-client layouts. Missing or shifted `CIDn` entries would alter per-client routing or priority behavior for all higher client IDs.
- Some register comments have no visible field macros in this slice, for example `MMEA1_DSM_CNTL2B`; this likely means the register has no generated field definitions here or is represented elsewhere. Consumers must not infer a full register layout from a comment alone.
- The file is generated hardware contract data. Manual edits should be treated as high risk unless regenerated from the authoritative register database or checked against hardware documentation.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the preceding `MMEA1_DSM_CNTL2` and `MMEA1_DSM_CNTL*` definitions. This chunk starts exactly at the `MMEA1_DSM_CNTL2A` heading, but its semantic family begins earlier with related DSM controls.
- `MMEA1_DSM_CNTL2B` is visible only as a comment at line 16533, with no field definitions in this chunk. Whether it is intentionally empty, reserved, or defined elsewhere requires adjacent generated data or hardware documentation.
- The chunk begins the `mmhub_ea_mmeadec2` address block at line 16641. Other MMEA address blocks and equivalent `MMEA0`, `MMEA1`, `MMEA3`, or later `MMEA2` control/status definitions are outside this range.
- The chunk ends inside `MMEA2_IO_WR_PRI_URGENCY_MASKING`. Lines after 18864 complete the remaining mask constants for `CID2` through `CID31`, then continue into IO quantized priority threshold registers.
- The matching register addresses, base indices, reset defaults, and all runtime programming paths are outside this chunk.
