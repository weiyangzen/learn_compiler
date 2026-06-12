# Chunk Research: chunk_17a3c71eca01_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`
Line range: 7097-9533

## Overview

This chunk is a generated AMD MMHUB 1.0 ASIC register shift/mask header fragment. It contains only preprocessor constants and generated register/address-block comments; there are no functions, structs, includes, conditionals, or executable statements in the visible range.

The range starts inside the tail of the `MMEA1_DSM_CNTLA` mask list, then covers the rest of several MMEA1 diagnostic/control registers, multiple MMHUB power-controller (`PCTL`) blocks, L1 TLB status and performance counter fields, UTC L2/VM L2 control and protection-fault fields, all `VM_CONTEXT[0-15]_CNTL` field layouts, all invalidate-engine semaphore/request/ack/address-range layouts for engines 0-17, all VM context page-table base and start-address fields, and the beginning of the VM context page-table end-address sequence through `VM_CONTEXT3_PAGE_TABLE_END_ADDR_LO32`.

## APIs

The exported API is the macro namespace for MMIO bitfield composition and extraction:

- Register-field shifts use the form `<REGISTER>__<FIELD>__SHIFT`.
- Register-field masks use the form `<REGISTER>__<FIELD>_MASK`.
- Mask constants use hexadecimal 32-bit values with an `L` suffix; shift constants are hexadecimal bit positions.
- Address-block comments group generated hardware areas such as `mmhub_pctldec`, `mmhub_l1tlb_vml1dec`, `mmhub_l1tlb_vml1pldec`, `mmhub_l1tlb_vml1prdec`, `mmhub_utcl2_atcl2dec`, `mmhub_utcl2_vml2pfdec`, and `mmhub_utcl2_vml2vcdec`.

Main macro surfaces visible in this chunk:

- `MMEA1_DSM_CNTL2` and `MMEA1_DSM_CNTL2A` expose error-injection enables, injection-delay selectors, and global inject delay for DRAM/GMI/IO read/write command, data, page, and return tag memories. The chunk also includes tail `MMEA1_DSM_CNTLA` masks and empty comments for `MMEA1_DSM_CNTLB` and `MMEA1_DSM_CNTL2B`.
- `MMEA1_CGTT_CLK_CTRL`, `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, and `MMEA1_MISC2` expose clock-gating override delays, EDC bypass/count/DED propagation controls, SDP response error status and clear bits, and CSGROUP arbitration/burst-limit fields.
- `PCTL_MISC`, `PCTL_MMHUB_DEEPSLEEP`, `PCTL_MMHUB_DEEPSLEEP_OVERRIDE`, `PCTL_PG_IGNORE_DEEPSLEEP`, and `PCTL_PG_DAGB` expose global MMHUB power-controller deep-sleep, idle-threshold, ACK-ignore, PGFSM status, and DS0-DS16 control bits.
- `PCTL[0-2]_RENG_*`, `PCTL[0-2]_MISC`, and `PCTL[0-2]_STCTRL_REGISTER_SAVE_*` expose register-engine RAM index/data, execute-on-power-up/now/register-update controls, critical register locks, tile idle thresholds, register-save ranges, and register-save exclusion slots for three PCTL instances.
- `MC_VM_MX_L1_TLB[0-7]_STATUS` exposes per-L1 TLB busy and parity-error flags.
- `MC_VM_MX_L1_PERFCOUNTER[0-3]_CFG`, `MC_VM_MX_L1_PERFCOUNTER_RSLT_CNTL`, `MC_VM_MX_L1_PERFCOUNTER_LO`, and `MC_VM_MX_L1_PERFCOUNTER_HI` expose L1 performance-counter event selection, mode, enable/clear, start/stop triggers, counter values, and compare values.
- `ATC_L2_*` exposes address-translation-cache L2 request-credit, cache invalidation, cache data, parity status, memory power, and clock-gating fields.
- `VM_L2_CNTL*`, `VM_L2_STATUS`, `VM_DUMMY_PAGE_FAULT_*`, `VM_L2_PROTECTION_FAULT_*`, `VM_L2_CONTEXT1_IDENTITY_APERTURE_*`, `VM_L2_CONTEXT_IDENTITY_PHYSICAL_OFFSET_*`, `VM_L2_MM_GROUP_RT_CLASSES`, `VM_L2_BANK_SELECT_RESERVED_CID*`, `VM_L2_CACHE_PARITY_CNTL`, and `VM_L2_CGTT_CLK_CTRL` expose VM L2 cache enable/sizing/invalidation, address-mode, identity aperture, dummy-page fault, protection fault, parity injection/checking, reserved-client bank selection, real-time class grouping, and clock-gating fields.
- `VM_CONTEXT[0-15]_CNTL` exposes repeated per-context enable, page-table depth/block size, retry policy, and per-fault interrupt/default controls.
- `VM_CONTEXTS_DISABLE` exposes one disable bit for each VM context 0-15.
- `VM_INVALIDATE_ENG[0-17]_SEM`, `REQ`, `ACK`, and `ADDR_RANGE_{LO32,HI32}` expose per-engine invalidation semaphores, per-VMID invalidate request and acknowledgement bitmaps, flush type, L1/L2 PTE/PDE invalidation control bits, protection-fault-status clear requests, and logical page address ranges.
- `VM_CONTEXT[0-15]_PAGE_TABLE_BASE_ADDR_{LO32,HI32}` and `VM_CONTEXT[0-15]_PAGE_TABLE_START_ADDR_{LO32,HI32}` expose page directory entry and logical start page fields for all contexts. `VM_CONTEXT[0-3]_PAGE_TABLE_END_ADDR_*` begins at the chunk tail, but context 3 is incomplete here.

No callable C API is implemented in this chunk. Runtime code consumes these constants through AMDGPU register helper macros that combine matching offset symbols with these generated `__SHIFT` and `_MASK` definitions.

## Control Flow

There is no runtime control flow. The only ordering is generated register-map order:

1. Finish MMEA1 data-storage/error-injection and local control/status fields.
2. Enter `mmhub_pctldec` and define global and per-instance power-controller/deep-sleep/register-save bit layouts.
3. Enter L1 TLB address blocks for status and performance counter control/readback.
4. Enter UTC L2 and VM L2 address blocks for ATC L2, VM L2 cache, fault, identity mapping, parity, and clock-gating bit layouts.
5. Enter `mmhub_utcl2_vml2vcdec` and enumerate VM context controls, invalidate engines, invalidate ranges, and page-table address registers.

Driver control paths are outside this header. They will typically read-modify-write registers by masking and shifting values with these macros. The generated ordering matters mainly for human review and diffing against the hardware register database, not for C execution.

## State

This chunk defines static compile-time state: the bit layout contract between the driver and MMHUB 1.0 hardware. The state is immutable in C, but each macro controls how mutable hardware state is programmed or decoded.

Important state groups:

- Error injection and diagnostics: DSM control fields select which command/data/page/tag memories inject errors, when injection occurs, and how MMEA1 error status is cleared or reported.
- Power and clock state: MMEA1 and L2 `CGTT_CLK_CTRL`, `PCTL_*_DEEPSLEEP`, `PCTL_PG_*`, `ATC_L2_MEM_POWER_LS`, and `PCTL[0-2]_MISC` fields govern deep sleep, memory light sleep, clock-gating hysteresis, and force/override bits.
- Register-save state: `PCTL[0-2]_STCTRL_REGISTER_SAVE_RANGE*` and `*_EXCL_SET*` define ranges and exclusions used by power-management save/restore logic.
- Translation cache and performance state: L1 TLB busy/parity status, L1 performance-counter configuration/result controls, ATC L2 cache data/status, and VM L2 cache sizing/update/invalidation fields.
- Fault handling state: dummy page fault address/control, protection fault enable/default/interrupt/crash policy, client-ID interrupt masks, fault status fields (`CID`, `RW`, `ATOMIC`, `VMID`, `VF`, `VFID`), fault logical address, and default physical fault address.
- Identity mapping state: context-1 identity aperture low/high bounds and physical offset fields.
- VM context state: per-context enablement, page-table format, retry behavior, individual fault interrupt/default routing, bulk context disable bits, page table base/start/end address registers, and invalidate-engine semaphores/requests/acks/ranges.

The repeated `VM_CONTEXT[0-15]_*` and `VM_INVALIDATE_ENG[0-17]_*` series are semantically separate hardware instances even when their bit layouts are identical.

## Dependencies

This fragment depends on adjacent parts of the same generated header for the file guard, earlier MMEA1 fields, and later VM context page-table end-address fields. It also depends on the matching register offset header for MMHUB 1.0, because shift/mask macros are useful only when paired with the corresponding register offsets.

Expected downstream consumers are AMDGPU MMHUB/GMC code paths that program GPU virtual memory, invalidate TLBs, configure page-table bases/ranges, handle VM faults, and control MMHUB power/clock/debug registers. Typical helper dependencies include register access macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `WREG32`, `RREG32`, or generated field-list helpers that resolve to these symbols.

The numeric values are hardware-generation specific. Similar macro names in other `mmhub_*_sh_mask.h` headers or other ASIC generations cannot be substituted safely.

## Risks

- The chunk starts at line 7097 after the beginning of `MMEA1_DSM_CNTLA`; only the final four masks for that register are visible here. A merged per-file report must use the previous chunk for the complete `MMEA1_DSM_CNTLA` shift/mask set.
- `MMEA1_DSM_CNTLB` and `MMEA1_DSM_CNTL2B` appear only as comments with no field macros in this range. That may be intentional generated output, but validation against the offset/header generator is needed before assuming those registers have no fields.
- The chunk ends at line 9533 in the middle of the page-table end-address series, after `VM_CONTEXT3_PAGE_TABLE_END_ADDR_LO32` and before its `HI32` field plus contexts 4-15. The next chunk is required for complete VM context end-bound coverage.
- These macros directly affect MMIO bit manipulation. A wrong shift, mask, or instance number can silently write the wrong hardware bits, causing VM faults, stale TLB entries, incorrect page-table bounds, broken fault attribution, or bad power-management behavior.
- Repeated instance families create copy/paste risk. `VM_CONTEXT0` through `VM_CONTEXT15`, invalidate engines 0-17, and PCTL instances 0-2 must preserve intended per-instance differences such as PCTL0's wider register-engine index/range fields versus PCTL1/2.
- Several fields are security- and isolation-sensitive: VMID invalidation bitmaps, page-table base/start/end addresses, fault retry/default/interrupt controls, identity apertures, default fault physical addresses, and client-ID fault masks. Incorrect layouts can weaken isolation or make faults hard to diagnose.
- Error-injection and parity-force fields are diagnostic controls. If production paths write them accidentally due to mask drift, they can create artificial memory/cache errors.
- Power and clock-gating fields have sequencing sensitivity in the driver even though the header has no sequencing logic. Misprogramming deep-sleep, register-save, or clock-gating override bits can cause hangs or state loss across power transitions.

## Unresolved Cross-Chunk References

- Complete `MMEA1_DSM_CNTLA` definitions before line 7097 are outside this chunk.
- Earlier file chunks contain the include guard, global generated-header context, MMHUB offset pairing assumptions, and preceding MMEA0/MMEA1 register families.
- Later chunks are needed for `VM_CONTEXT3_PAGE_TABLE_END_ADDR_HI32`, `VM_CONTEXT4-15_PAGE_TABLE_END_ADDR_*`, and any remaining VM/MMHUB registers after the page-table end-address series.
- Runtime meaning depends on matching offset macros in the MMHUB 1.0 offset header and on AMDGPU MMHUB/GMC code that applies these masks during VM setup, TLB invalidation, fault handling, and power management.
