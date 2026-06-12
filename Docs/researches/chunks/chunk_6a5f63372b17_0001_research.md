# Chunk Research: chunk_6a5f63372b17_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`
Line range: 1-2478

## Scope

This chunk is the opening slice of the generated AMDGPU MMHUB 9.4.1 register-offset header. It contains copyright/license text, the start of the include guard `_mmhub_9_4_1_OFFSET_HEADER`, and C preprocessor register-address macros only. No functions, structs, enums, inline helpers, executable statements, or runtime branches are defined in this range.

Each visible register normally appears as a pair:

- `mm...` gives the register offset token used by SOC15 register helpers.
- `mm..._BASE_IDX` gives the register-base index, consistently `1` for the visible MMHUB 9.4.1 macros in this chunk.

The chunk covers complete DAGB decoder address blocks `mmhub_dagb_dagbdec0` through `mmhub_dagb_dagbdec4`, complete EA/MMEA decoder blocks `mmhub_ea_mmeadec0` and `mmhub_ea_mmeadec1`, and the leading partial part of `mmhub_ea_mmeadec2`. The requested range ends at line 2478 on the offset macro `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS01`; its matching `_BASE_IDX` line and the rest of MMEA2 are outside this chunk.

## APIs And Data Defined

The exported API is a large set of preprocessor constants consumed by AMDGPU MMIO access macros such as `SOC15_REG_ENTRY`, `RREG32_SOC15`, `RREG32_SOC15_OFFSET`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET`.

Visible address blocks:

- Lines 26-1303: `mmhub_dagb_dagbdec0` through `mmhub_dagb_dagbdec4`, with hardware base addresses `0x68000`, `0x68200`, `0x68400`, `0x68600`, and `0x68800`. The generated offsets run from `mmDAGB0_RDCLI0` at `0x0000` through `mmDAGB4_RESERVE13` at `0x027f`.
- Lines 1306-1773: `mmhub_ea_mmeadec0`, base address `0x68a00`, with offsets from `mmMMEA0_DRAM_RD_CLI2GRP_MAP0` at `0x0280` through `mmMMEA0_EDC_CNT3` at `0x0394`.
- Lines 1776-2243: `mmhub_ea_mmeadec1`, base address `0x68f00`, with offsets from `mmMMEA1_DRAM_RD_CLI2GRP_MAP0` at `0x03c0` through `mmMMEA1_EDC_CNT3` at `0x04d4`.
- Lines 2246-2478: the first part of `mmhub_ea_mmeadec2`, base address `0x69400`, from `mmMMEA2_DRAM_RD_CLI2GRP_MAP0` at `0x0500` through `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS01` at `0x0573`.

The DAGB blocks define per-decoder read/write client and arbitration-control offsets. Each instance has the same register pattern: `RDCLI0`-`RDCLI15`, read control/GMI/address/output/lazy-timer/clock-control registers, read VC controls, read pending/status/credit registers, `WRCLI0`-`WRCLI15`, write control/GMI/address/data/output/lazy-timer/clock-control registers, write VC controls, write pending/status/credit registers, GPU snoop override registers, FIFO/full/credit status registers, performance counter low/high/config/result control registers, and reserved slots.

The MMEA blocks define external-address/effective-address decoder offsets. MMEA0 and MMEA1 are complete in this range and include DRAM/GMI/IO client-to-group maps, group-to-VC maps, lazy and CAM controls, page/group burst controls, priority age/queuing/fixed/urgency/quantum registers, address normalization ranges, DRAM/GMI hole and non-power-of-two channel controls, bank/misc decode configuration, DRAM/GMI hash and harvest controls, replicated `ADDRDEC0`-`ADDRDEC2` chip-select decode tables, SDP arbitration/priority/credits/reserve/request controls, misc/latency/performance counter registers, EDC counters, DSM controls, clock control, error status, and address-decode select registers.

MMEA2 begins with the same generated layout as MMEA0/MMEA1 but is incomplete in this chunk. The visible MMEA2 portion includes DRAM/GMI mapping and priority registers, address-normalization and address-hash controls, and the beginning of `ADDRDEC0` through `COL_SEL_HI_CS01`.

## Control Flow

There is no runtime control flow in this chunk. The macros participate in control flow indirectly when driver code token-pastes or passes them to MMIO helper macros.

Typical consuming flow:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` includes `mmhub/mmhub_9_4_1_offset.h` together with the matching `mmhub_9_4_1_sh_mask.h` and `mmhub_9_4_1_default.h`.
2. Code passes an `mm...` offset macro to SOC15 register helpers, sometimes with an additional per-instance offset.
3. Matching field masks from `mmhub_9_4_1_sh_mask.h` are used with helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and `SOC15_REG_FIELD`.

Visible examples from the consumer include DAGB stride calculations such as `mmDAGB1_WRCLI_GPU_SNOOP_OVERRIDE - mmDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and `mmDAGB1_CNTL_MISC2 - mmDAGB0_CNTL_MISC2`, plus RAS/EDC tables that reference `mmMMEA0_EDC_CNT`, `mmMMEA1_EDC_CNT`, `mmMMEA2_EDC_CNT`, and sibling EDC/error-status registers.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state that consumers can read or write:

- DAGB register offsets describe read/write client routing, outstanding-request status, VC controls, TLB/data/misc credits, FIFO fullness/emptiness, GPU snoop override behavior, clock gating controls, delay/misc controls, and local performance counters.
- MMEA register offsets describe DRAM/GMI/IO request grouping, virtual channel mapping, priority and arbitration policy, address normalization, address decode/hash/chip-select mapping, SDP arbitration, latency sampling, EDC/DSM/error state, and performance counters.
- `_BASE_IDX` values select the SOC15 register base table entry. In this chunk they are all `1`; changing these values would redirect otherwise-correct register offsets to a different base mapping.

Incorrect macro data would not corrupt local memory in this header, but would cause consumers to access the wrong MMIO register or wrong instance. That can misprogram memory routing, address decode, snoop overrides, error handling, or performance/RAS accounting.

## Dependencies

- Direct C consumer found in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which includes this offset header on line 27.
- Matching generated metadata headers: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h` supplies field shifts/masks, and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies reset/default values.
- Register access depends on SOC15 AMDGPU helpers from the surrounding driver stack (`soc15.h`, `soc15_common.h`, and AMDGPU register accessor macros). Those helpers expect exact `mm...` names and `_BASE_IDX` companions.
- Similar MMHUB generation headers exist for other ASIC versions, but the numeric offsets and base-index values here are ASIC-specific contract data and should not be inferred from older `mmhub_1_0`, `mmhub_2_0_0`, or `mmhub_9_3_0` files.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-word offset error can silently redirect MMIO reads/writes to a different MMHUB register.
- Macro spelling is part of the API. Generated tables, token-pasting helpers, and driver references depend on exact names such as `mmDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and `mmMMEA0_EDC_CNT`.
- Repeated instance blocks must stay aligned. DAGB0-4 use a regular `0x80` register-offset stride, and MMEA0-2 use a regular `0x140` offset stride; driver code and human review may depend on those relationships.
- The visible `_BASE_IDX` values are uniformly `1`; replacing them with values copied from older ASIC headers where base index `0` appears would be a hardware-addressing bug.
- Some gaps are intentional generated register-space holes, especially inside MMEA blocks before IO registers, EDC/DSM controls, and later status registers. These gaps should not be compacted.
- Reserved DAGB registers are still named offsets. Removing or renumbering them would alter the visible register map and break alignment with hardware documentation/default headers.
- This file is generated-style hardware contract data. Manual edits risk desynchronizing offsets from masks/defaults and from the register database that produced the file.

## Unresolved Cross-Chunk References

- Line 2478 ends on `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS01`; line 2479, outside this chunk, defines its `_BASE_IDX` companion.
- The rest of MMEA2 is outside this chunk, including `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS23`, remaining `ADDRDEC0` row/mapper selects, all `ADDRDEC1` and `ADDRDEC2` tables, IO/SDP/performance/EDC/DSM/error-status registers, and `mmMMEA2_EDC_CNT3`.
- Later chunks contain MMEA3/MMEA4 and many other MMHUB blocks, including PCTL, L1TLB, ATCL2, VML2, and VM shared blocks used heavily by `mmhub_v9_4.c`.
- Field meanings for all registers are outside this offset header and must be resolved through `mmhub_9_4_1_sh_mask.h`.
- Default/reset values are outside this offset header and must be resolved through `mmhub_9_4_1_default.h`.
- The closing `#endif` for `_mmhub_9_4_1_OFFSET_HEADER` is outside this chunk, so include-guard completeness cannot be verified from this range alone.
