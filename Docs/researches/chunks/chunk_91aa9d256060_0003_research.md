# Chunk Research: chunk_91aa9d256060_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`
Line range: 4779-7158

## Scope and Role

This chunk is a generated-style AMD MMHUB 9.1 register bitfield header segment. It contains only C preprocessor constants: `__SHIFT` values and matching `_MASK` values for 32-bit MMIO register fields.

The range starts in the tail of `MMEA1_DRAM_RD_CLI2GRP_MAP0`, then covers MMEA1 DRAM arbitration and address-decode fields, MMEA1 IO arbitration and SDP fields, MMEA1 latency/performance/error-injection fields, MMHUB power-control (`PCTL*`) fields, L1 TLB status/performance fields, and the beginning of VM L2 SAW control fields. It ends inside `VM_L2_SAW_CNTL3`, before that register's masks and remaining fields.

This file does not implement executable logic. Its role is to provide symbolic bit positions and masks used by AMDGPU MMHUB code when composing, updating, or decoding register values.

## Visible API Surface

- `MMEA1_DRAM_RD_CLI2GRP_MAP0` tail plus `MMEA1_DRAM_RD_CLI2GRP_MAP1`, `MMEA1_DRAM_WR_CLI2GRP_MAP0`, and `MMEA1_DRAM_WR_CLI2GRP_MAP1` map client IDs (`CID0`-`CID31`) into 2-bit DRAM arbitration groups for read and write traffic.
- `MMEA1_DRAM_RD_GRP2VC_MAP` and `MMEA1_DRAM_WR_GRP2VC_MAP` map four DRAM arbitration groups to 3-bit virtual-channel IDs.
- `MMEA1_DRAM_RD_LAZY` and `MMEA1_DRAM_WR_LAZY` define per-group delay fields.
- `MMEA1_DRAM_RD_CAM_CNTL` and `MMEA1_DRAM_WR_CAM_CNTL` define per-group CAM depth and reorder-limit fields.
- `MMEA1_DRAM_PAGE_BURST`, `MMEA1_DRAM_*_PRI_AGE`, `MMEA1_DRAM_*_PRI_QUEUING`, `MMEA1_DRAM_*_PRI_FIXED`, `MMEA1_DRAM_*_PRI_URGENCY`, and `MMEA1_DRAM_*_PRI_QUANT_PRI1/2/3` define DRAM read/write burst limits and priority-calculation knobs: aging rates, age coefficients, queuing coefficients, fixed coefficients, urgency coefficients/modes, and quantized-priority thresholds.
- `MMEA1_ADDRNORM_*` registers describe address normalization base, limit, offset, and DRAM-hole controls for two address ranges.
- `MMEA1_ADDRDEC_BANK_CFG`, `MMEA1_ADDRDEC_MISC_CFG`, `MMEA1_ADDRDECDRAM_ADDR_HASH_*`, and `MMEA1_ADDRDECDRAM_HARVEST_ENABLE` expose DRAM/GMI bank masks, channel/rank masks, VCM enables, address-hash XOR controls for banks/PC/CS, and forced bank harvest controls.
- `MMEA1_ADDRDEC0_*` and `MMEA1_ADDRDEC1_*` define two repeated address-decoder instances. Each instance has CS and secondary-CS base-address enables, address masks for CS01/CS23 and SECCS01/SECCS23, address geometry fields, bank/row selectors, column selectors, rank-map selectors, channel-bit selectors, and row-MSB inversion controls.
- `MMEA1_IO_RD_CLI2GRP_MAP0/1` and `MMEA1_IO_WR_CLI2GRP_MAP0/1` mirror the client-to-group mapping model for IO read/write traffic.
- `MMEA1_IO_RD_COMBINE_FLUSH`, `MMEA1_IO_WR_COMBINE_FLUSH`, `MMEA1_IO_GROUP_BURST`, `MMEA1_IO_*_PRI_AGE`, `MMEA1_IO_*_PRI_QUEUING`, `MMEA1_IO_*_PRI_FIXED`, `MMEA1_IO_*_PRI_URGENCY`, `MMEA1_IO_*_PRI_URGENCY_MASK`, and `MMEA1_IO_*_PRI_QUANT_PRI1/2/3` define IO combine-flush timers, group burst limits, group-priority coefficients, urgency modes, per-CID urgency masks, and quantized-priority thresholds.
- `MMEA1_SDP_ARB_DRAM` and `MMEA1_SDP_ARB_FINAL` expose SDP arbitration burst limits, early read/write switching controls, read-only VC selectors, and error response actions.
- `MMEA1_SDP_DRAM_PRIORITY`, `MMEA1_SDP_IO_PRIORITY`, `MMEA1_SDP_CREDITS`, `MMEA1_SDP_TAG_RESERVE0/1`, `MMEA1_SDP_VCC_RESERVE0/1`, `MMEA1_SDP_VCD_RESERVE0/1`, and `MMEA1_SDP_REQ_CNTL` define SDP group priorities, response/tag credit limits, per-VC reserve pools, pass-posted-write overrides, request-chain override, and inner-domain mode.
- `MMEA1_MISC` and `MMEA1_MISC2` define relative-priority arbitration mode bits, RRET swap mode, link-manager thresholds/delays, CS preference/switching controls, CS group swap bits, and CS-group burst limit data fields.
- `MMEA1_LATENCY_SAMPLING` selects sampler sources and transaction types for DRAM/GMI/IO read/write/atomic traffic, plus VC fields for two samplers.
- `MMEA1_PERFCOUNTER_LO`, `MMEA1_PERFCOUNTER_HI`, `MMEA1_PERFCOUNTER0_CFG`, `MMEA1_PERFCOUNTER1_CFG`, and `MMEA1_PERFCOUNTER_RSLT_CNTL` define MMEA1 counter value, compare, event selection, mode, enable, clear, trigger, and stop-on-saturate fields.
- `MMEA1_EDC_CNT` and `MMEA1_EDC_CNT2` expose SEC/DED/SED counters for DRAM, GMI, IO, return-tag, command-memory, data-memory, and page-memory structures.
- `MMEA1_DSM_CNTL`, `MMEA1_DSM_CNTLA`, `MMEA1_DSM_CNTL2`, and `MMEA1_DSM_CNTL2A` expose diagnostic/error-injection controls for the same internal memories: irritator data, single-write enables, error-inject enables, inject-delay selectors, and a shared inject delay. `MMEA1_DSM_CNTLB` and `MMEA1_DSM_CNTL2B` appear as empty register comments in this range.
- `MMEA1_CGTT_CLK_CTRL`, `MMEA1_EDC_MODE`, and `MMEA1_ERR_STATUS` define clock-gating override bits, EDC count/propagation/bypass mode bits, SDP read/write response status, data parity error, error clear, and busy-on-error bits.
- The `mmhub_pctldec` address block contains `PCTL_MISC`, deep-sleep masks/overrides, power-gating ignore masks, DAGB masks, and repeated `PCTL0`, `PCTL1`, and `PCTL2` register-engine (`RENG`) control fields. Each `PCTLn` group has RAM index/data, execute controls, miscellaneous lock/idle/low-power bits, register-save ranges, and register-save exclusion sets.
- The `mmhub_l1tlb_vml1dec` block defines `MC_VM_MX_L1_TLB0_STATUS` through `MC_VM_MX_L1_TLB7_STATUS`, each with `BUSY` and `FOUND_PARITY_ERRORS` bits.
- The `mmhub_l1tlb_vml1pldec` and `mmhub_l1tlb_vml1prdec` blocks define L1 TLB performance counter configuration, result control, and counter low/high value fields.
- The `mmhub_l1tlb_vmtlspfdec` block begins VM L2 SAW controls. `VM_L2_SAW_CNTL` exposes L2 cache enable, fragment processing, PTE/PDE endian swap modes, PDE0 tag/split modes, LRU update policy, default-page behavior, queue size, fault classification, context identity access, identity fragment size, and cache tag index swap fields. `VM_L2_SAW_CNTL2` exposes L1/L2 invalidate controls, invalidate-per-domain disable, bigK cache options, invalidate mode, VMID mode, and PDE cache effective size. `VM_L2_SAW_CNTL3` starts with bank select, update mode, and wildcard reference-value shifts.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants in register access expressions.

The implied use pattern is:

1. Select the register address through a companion MMHUB offset/header definition.
2. Compose or isolate a field using the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants from this file.
3. Read, write, or update the hardware register through AMDGPU MMIO helpers elsewhere.

The sequencing semantics are hardware-level and only visible through register families. For example, address-decoder setup needs base/mask/config/select registers to agree; TLB invalidation fields in `VM_L2_SAW_CNTL2` depend on L1/L2 cache state configured through `VM_L2_SAW_CNTL`; and EDC/DSM fields likely belong to diagnostic flows where mode, inject-enable, status, and counters are used together.

## State Model

- All state represented here is hardware register state, not C storage. The macros describe bit positions inside 32-bit MMIO registers.
- Naming follows the generated convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. A field whose source name already ends in `MASK` produces names such as `CID0_MASK_MASK`.
- Repeated hardware structures are represented by repeated register groups:
  - DRAM and IO read/write client maps for `CID0`-`CID31`.
  - Four arbitration groups for DRAM and IO priority/coefficient registers.
  - Two address normalization windows and two address decoder instances.
  - Primary and secondary chip-select pairs (`CS01`, `CS23`, `SECCS01`, `SECCS23`).
  - Eight L1 TLB status instances and four L1 TLB performance-counter config instances.
  - Three PCTL register-engine/control instances.
- Most fields are packed into 32-bit registers with contiguous masks. Full-width masks such as counter low values, RENG RAM data, and full address masks use `0xFFFFFFFFL` or `0xFFFFFFFEL`.
- Many fields are enable, clear, reset, invalidate, error-inject, or status bits. Their names imply side effects in hardware even though this header only declares constants.

## Dependencies and Integration Points

- This header depends on companion MMHUB 9.1 register offset/address headers for actual MMIO addresses. This chunk only supplies shifts and masks.
- Driver call sites likely combine these definitions with AMDGPU register helper macros for field packing and register read-modify-write operations. Those helpers are outside this chunk.
- The MMEA1 arbitration and SDP constants integrate with MMHUB memory/client request scheduling, virtual-channel mapping, credit reservation, and response handling code.
- The address normalization and address decoder constants integrate with memory topology setup, DRAM/GMI channel/rank/bank selection, hashing, harvesting, and chip-select range programming.
- The latency and performance counter constants integrate with profiling or debug paths that configure selected events, trigger collection, and read result registers.
- EDC and DSM constants integrate with reliability, diagnostics, and error-injection paths. Correct interpretation depends on hardware documentation or consumer code outside this range.
- PCTL constants integrate with power gating, deep sleep, register save/restore, and register-engine microprogram flows.
- L1 TLB and VM L2 SAW constants integrate with VM/TLB cache configuration, invalidation, page-walk behavior, and fault handling.

## Risks and Invariants

- This range begins mid-register. The first visible lines are only the tail masks for `MMEA1_DRAM_RD_CLI2GRP_MAP0`; the matching shifts and lower `CID` masks are in the previous chunk.
- This range ends mid-register. `VM_L2_SAW_CNTL3` has visible shift definitions but no masks in this chunk, so it is incomplete here.
- Because the file encodes hardware bit positions, any one-bit shift or mask error can silently program the wrong field. The risk is high in repeated groups such as `CID0`-`CID31`, `CS01`/`CS23`, `PCTL0`-`PCTL2`, and TLB0-TLB7 where patterns are visually similar.
- `0xFFFFFFFFL`, `0xFFFF0000L`, `0xF0000000L`, and `0x80000000L` constants should be treated as unsigned 32-bit register values by consumers; signed promotion can be surprising in plain C expressions.
- Fields named `CLEAR`, `CLEAR_ALL`, `INVALIDATE_*`, `ENABLE_ERROR_INJECT`, `BYPASS`, `SOFT_OVERRIDE_*`, `FORCE_*`, and `BUSY_ON_ERROR` can have destructive or persistent hardware effects. Consumers must avoid casual read-modify-write sequences that set side-effect bits accidentally.
- Address decoder fields are tightly coupled. Base, mask, geometry, bank/column/row selectors, hash controls, and harvest bits must be programmed consistently or memory addresses can decode incorrectly.
- Priority, credit, VC, and burst-limit fields affect scheduling fairness and forward progress. Invalid combinations could starve traffic classes or violate protocol credit assumptions.
- Empty comments for `MMEA1_DSM_CNTLB` and `MMEA1_DSM_CNTL2B` may be intentional generated placeholders. Tooling should preserve them rather than assuming missing definitions are accidental.

## Unresolved Cross-Chunk References

- The start of `MMEA1_DRAM_RD_CLI2GRP_MAP0` is before line 4779 and is needed for a complete view of the DRAM read client-map register.
- The rest of `VM_L2_SAW_CNTL3` continues after line 7158, including its masks and likely additional L2 cache update fields.
- Companion register address/offset definitions are not in this slice and are needed to map these masks to actual MMIO offsets.
- Consumer code that programs MMEA1 arbitration, address decode, SDP, EDC/DSM, PCTL, L1 TLB, and VM L2 SAW registers is outside this chunk.
- Hardware reset values, legal enumerations for multi-bit fields, write-one-to-clear semantics, and required sequencing constraints are not encoded in this header and must be recovered from adjacent driver code, generated register metadata, or hardware documentation.
