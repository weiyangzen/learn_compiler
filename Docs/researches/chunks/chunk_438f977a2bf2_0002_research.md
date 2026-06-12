# Chunk Research: chunk_438f977a2bf2_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`
Line range: 2365-4744

## Scope

This chunk is a generated AMDGPU MMHUB 3.3.0 register shift/mask header segment. It contains preprocessor constants only: no functions, structs, storage, or executable control flow. The public API surface is the set of `#define` symbols following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these with matching register address definitions from sibling MMHUB headers and with AMDGPU register access helpers to pack, unpack, set, clear, and test hardware register fields.

The chunk begins inside the `DAGB0` group at `DAGB0_PERFCOUNTER1_CFG` and ends inside `MMVM_CONTEXT7_CNTL`, before the remaining context 7 fault masks and before later VM context/invalidation/system-aperture definitions.

## Register Families And APIs

### DAGB0 SDP, L1TLB, And Performance Fields

Lines 2365-2747 finish part of the `DAGB0` register family:

- `DAGB0_PERFCOUNTER1_CFG`, `DAGB0_PERFCOUNTER2_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL` define performance counter event selection, event ranges, mode, enable, clear, start/stop triggers, global enable, global clear, and stop-on-saturate bits.
- `DAGB0_L1TLB_REG_RW` exposes write/read control bits for L1TLB register access plus a large reserved mask.
- `DAGB0_RESERVE1` through `DAGB0_RESERVE4` are full-width reserved words.
- `DAGB0_SDP_*` defines SDP read bandwidth limiting, priority override, read/write VC priority, client-to-VC mapping, enable, credits, tag/VC credit reservations, error status, request-control overrides, always-on link-manager settings, misc link/early write-return behavior, arbitration behavior, clock-gating/timing, and latency sampler selection.

State exposed here is mostly hardware configuration and status: queue credits, VC mapping, bandwidth throttles, request blocking, fatal/completion error controls, parity/data status flags, busy/error behavior, clock-gating delays, and sampled latency selector fields. The error/status macros are riskier than simple config fields because fields such as `CLEAR_ERROR_STATUS`, `BUSY_ON_ERROR`, interrupt-on-fatal controls, and `REQUESTS_BLOCKED` likely have write-to-clear or live-hardware side effects determined by the register spec and access path outside this file.

### PCTL Power Control And Save/Restore Fields

Lines 2748-3496 introduce `addressBlock: mmhub_pctldec` and define `PCTL_*` masks:

- `PCTL_CTRL` controls MMHUB power gating/deep-sleep behavior, timers, idle thresholds, RSMU/ZSC interactions, legacy mode, SDP disconnect, Z9 power transitions, SNR disable, and write-ack guard behavior.
- `PCTL_MMHUB_DEEPSLEEP_IB`, `PCTL_MMHUB_DEEPSLEEP_OVERRIDE`, `PCTL_MMHUB_DEEPSLEEP_OVERRIDE_IB`, `PCTL_PG_IGNORE_DEEPSLEEP`, and `PCTL_PG_IGNORE_DEEPSLEEP_IB` expose DS0-DS16, ATHUB, ALLIPS, and set/clear-style controls for deep-sleep and power-gating policy.
- `PCTL_SLICE{0,1}_CFG_DAGB_{WRBUSY,RDBUSY}` and `PCTL_SLICE{0,1}_CFG_DS_ALLOW(_IB)` define per-slice busy and deep-sleep allowance controls.
- `PCTL_UTCL2_MISC`, `PCTL_SLICE0_MISC`, and `PCTL_SLICE1_MISC` configure protection-fault halting, register-save behavior, shutdown handshakes, and busy/idle behavior.
- `PCTL_RENG_CTRL`, `PCTL_*_RENG_EXECUTE`, `PCTL_*_RENG_RAM_INDEX`, and `PCTL_*_RENG_RAM_DATA` expose register-engine command and RAM access fields.
- `PCTL_*_STCTRL_REGISTER_SAVE_RANGE{0..4}` and `PCTL_*_STCTRL_REGISTER_SAVE_EXCL_SET{0..1}` define base/limit and exclusion slots for state-controller save ranges for UTCL2 and both slices.
- `PCTL_STATUS` exposes config-done, interlock, fence request/ack, idle, PGFSM status, timeout count/clear, power state, and RENG RAM stale indicators.
- `PCTL_PERFCOUNTER_*` and `PCTL_RESERVED_{0..3}` provide PCTL counter access and generic reserved/debug bit packing.

These macros drive power-management state transitions rather than algorithmic control flow. The control flow lives in drivers that read status bits, write control bits, wait for fences/idle/stale bits, and possibly sequence register-engine commands. The risks are sequencing-sensitive: writing Z9, deep-sleep, register-save, timeout-clear, and fence-related fields without the expected driver ordering could hang MMHUB power transitions or lose context-save state.

### L1 TLB Status, Counters, And Fault Capture

Lines 3497-3648 cover L1 TLB decode blocks:

- `MMMC_VM_MX_L1_TLB0_STATUS` through `MMMC_VM_MX_L1_TLB7_STATUS` expose per-L1-TLB `BUSY`, `FOUND_PARITY_ERRORS`, and `FOUND_APERTURE_FAULTS` bits.
- `MMMC_VM_MX_L1_PERFCOUNTER{0..3}_CFG`, `MMMC_VM_MX_L1_PERFCOUNTER_RSLT_CNTL`, `MMMC_VM_MX_L1_PERFCOUNTER_LO`, and `MMMC_VM_MX_L1_PERFCOUNTER_HI` mirror the repeated performance counter API used elsewhere in this header.
- The `mmhub_l1tlb_mmvmtlspfdec` section defines `MMMC_VM_MX_L1_TLS0_CNTL` clear/update control bits, `MMMC_VM_MX_L1_TLS0_PROTECTION_FAULT_STATUS` fields for protection type, memory client ID, read/write direction, VMID, and atomic status, plus low/high logical page fault address registers.

The state represented here is live TLB activity, error detection, performance monitoring, and captured protection fault metadata. Cross-register sequencing is implied: software typically reads status/address fields, optionally allows subsequent fault updates, then clears fault status/address with the corresponding control bit.

### SAW L2 VM Control And Context 0

Lines 3649-3867 define a `MMVM_L2_SAW_*` family:

- `MMVM_L2_SAW_CNTL` through `MMVM_L2_SAW_CNTL4` configure L2 cache enablement, fragment processing, PTE/PDE endian swap modes, PDE0 cache behavior, LRU updates, default-page routing, queue size, fault classification, identity access mode, fragment size, cache tag/index behavior, invalidation, bank selection, associativity, effective sizes, force-miss controls, partition count, and VMC tap request attributes.
- `MMVM_L2_SAW_CONTEXT0_CNTL` defines context enable, page table depth/block size, and interrupt/default/save behavior for range, dummy-page, PDE0, valid, read, write, and execute protection faults.
- `MMVM_L2_SAW_CONTEXT0_CNTL2` adds clear-on-invalidate, subsequent fault interrupt/update behavior, and wait-for-idle-on-invalidate bits.
- `MMVM_L2_SAW_CONTEXT0_PAGE_TABLE_*` defines physical base and logical start/end page-number fields.
- `MMVM_L2_SAW_CONTEXTS_DISABLE` exposes disable bits for contexts 0-15.
- `MMVM_L2_SAW_PIPES_BUSY*` exposes 64-bit-style low/high busy bitmaps for pipe groups.

This section is strongly tied to VM setup and teardown sequencing. Driver control flow outside this header must configure page table base/start/end, context fault handling, cache behavior, then invalidate or wait for idle as needed. Mispacked masks here can corrupt page table addressing, disable the wrong VM context, or miss required idle waits.

### ATC L2 Translation Cache

Lines 3868-4014 define `addressBlock: mmhub_mmutcl2_mmatcl2dec` and `MM_ATC_L2_*` fields:

- `MM_ATC_L2_CNTL`, `CNTL2`, `CNTL3`, `CNTL4`, and `CNTL5` configure translation read/write request counts, host translation request counts, address-mod dependency behavior, cache invalidation mode, default-page routing, fragment/RT fragment sizes, bank selection, VMID mode, LRU update by write, wildcard reference, ATS request credits, active transaction limits, and clock/repeater behavior.
- `MM_ATC_L2_CACHE_DATA0..2` expose cache dump/readback data fields including data-valid, entry-valid, cached attributes, virtual page address high/low, and physical page address.
- `MM_ATC_L2_MM_GROUP_RT_CLASSES` is a full 32-bit real-time-class bitmap/word.
- `MM_ATC_L2_STATUS` and `STATUS2` expose busy/no-outstanding-request state and non-fatal/fatal IFIFO parity error info.
- `MM_ATC_L2_MISC_CG`, `MEM_POWER_LS`, `CGTT_CLK_CTRL`, and `SDPPORT_CTRL` define clock/memory light-sleep timing, clock-gating controls, busy override, and SDP port clock-enable/received flags.

These masks are dependencies for ATS/ATC cache management code. The cache-data fields imply an index/control register outside this immediate block or elsewhere in the file; this chunk only provides the data field masks.

### Main MMVM L2 Control, Faults, Cache Debug, And Credit Safety

Lines 4015-4440 define `addressBlock: mmhub_mmutcl2_mmvml2pfdec`:

- `MMVM_L2_CNTL`, `CNTL2`, `CNTL3`, `CNTL4`, and `CNTL5` configure the main VM L2 cache: enablement, fragment processing, PTE/PDE endian mode, PDE0 behavior, LRU updates, default page routing, split/effective sizes, queue size, fault classification, identity mode, address mode, invalidation, bank selection, associativity, force-miss controls, VMC tap request attributes, small-fragment size, walker priority client ID, walker fetch no-alloc/MTYPE, and clock-gating overrides.
- `MMVM_L2_STATUS` reports busy, found faults/parity, outstanding page requests, PDE/PTE request counters, and a `REQUEST_IN_SERVICE` field.
- `MMVM_DUMMY_PAGE_FAULT_*` defines dummy-page fault enable/clear and captured logical address.
- `MMVM_INVALIDATE_CNTL` exposes invalidation request mode and interrupt behavior.
- `MMVM_L2_PROTECTION_FAULT_CNTL`, `CNTL2`, `MM_CNTL3`, and `MM_CNTL4` define fault enable/interrupt/default/save policy, clear behavior, subsequent fault update/interrupt policy, wait-for-idle-on-invalidate, and protection-fault client group filters.
- `MMVM_L2_PROTECTION_FAULT_STATUS` records protection type, memory client ID, read/write/atomic status, VMID, context ID, and a more-faults indicator; paired address/default-address registers provide captured and default page addresses.
- Identity aperture and physical offset registers define context-identity logical ranges and physical offsets.
- `MMVM_L2_MM_GROUP_RT_CLASSES`, `MMVM_L2_BANK_SELECT_RESERVED_CID`, `MMVM_L2_BANK_SELECT_RESERVED_CID2`, `MMVM_L2_BANK_SELECT_MASKS`, `MMVM_L2_CACHE_PARITY_CNTL`, `MMVM_L2_GCR_CNTL`, `MMVM_L2_CGTT_*`, and `MMVM_L2_PTE_CACHE_DUMP_*` cover real-time class bitmaps, bank selection reservations, parity check/force controls, GCR client selection, clock-gating/busy behavior, and PTE cache dump selection/readback.
- `MMUTCL2_CREDIT_SAFETY_*` and `MMVML2_*_CREDIT_SAFETY_*` define 10-bit credit values plus update bits for return, invalidation request, IH fault interrupt, and walker fetch read-request paths.

This section has the highest fault-handling and cache-coherency sensitivity in the chunk. It is a constants-only dependency for VM invalidation, protection fault reporting, cache debug, parity injection/testing, and credit safety configuration. Fields named `CLEAR_*`, `INVALIDATE_*`, `WAIT_FOR_IDLE_*`, `FORCE_*`, and `UPDATE` should be treated as side-effecting when written through driver code.

### Per-VM Context Controls

Lines 4441-4744 introduce `addressBlock: mmhub_mmutcl2_mmvml2vcdec` and start the repeated `MMVM_CONTEXTn_CNTL` series:

- `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT6_CNTL` are complete in this chunk.
- `MMVM_CONTEXT7_CNTL` begins in this chunk but is incomplete at the line boundary.

Each complete context control register exposes the same field layout: context enable, page table depth, page table block size, retry policy for permission/invalid page faults, retry policy for other faults, and interrupt/default behavior for range, dummy-page, PDE0, valid, read, write, and execute protection faults. The context controls are dependencies for VMID/context setup code and must remain consistent with corresponding context address/base registers and invalidation controls in other chunks.

## Control Flow

There is no executable control flow in this chunk. The implied runtime flows are hardware-driver sequences that:

- pack field values with `*_MASK` and `*_SHIFT`,
- write control registers,
- poll status/busy/fence/ack bits,
- read captured fault/cache/status fields,
- clear fault or error status fields,
- issue invalidations and wait for completion/idle through registers defined here and in adjacent chunks.

The repeated naming conventions make this file suitable for macro-based register programming, but no ordering, locking, polling timeout, or read-modify-write policy is encoded here.

## State And Side Effects

The macros expose several categories of hardware state:

- Configuration state: cache enablement, fragment size, page table depth, page table block size, endpoint/VC mapping, priority, bandwidth, power-gating, clock-gating, credit limits, transaction limits, parity enablement, and real-time class mapping.
- Live status state: busy flags, FIFO/credit state, MMHUB idle/fence status, power status, outstanding request counters, no-outstanding-AT-request status, parity/fault status, stale RENG RAM indicators, and pipe busy bitmaps.
- Captured fault state: L1 TLS0 fault status/address, dummy page fault address, L2 protection fault status/address, fault default address, client ID, VMID, context ID, RW/atomic flags, and more-faults indicators.
- Side-effect control state: clear status/address bits, invalidation bits, wait-for-idle controls, update bits for credit safety registers, force-miss/force-parity bits, Z9 power transition bits, and register-engine execute bits.

Because all state is represented as constants, correctness depends on downstream code using masks and shifts exactly and preserving unrelated bits during read-modify-write operations.

## Dependencies

This chunk depends on adjacent and sibling generated headers for the complete register interface:

- Register address/offset definitions for the same registers are not in this `_sh_mask.h` segment.
- Earlier lines define preceding `DAGB0` fields, including the start of the DAGB0 perfcounter series and likely FIFO/credit/status fields referenced by the continuation in this chunk.
- Later lines continue `MMVM_CONTEXT7_CNTL`, define additional `MMVM_CONTEXTn_CNTL` entries, and include invalidation engine and system aperture/TLB controls referenced by VM setup flows.
- AMDGPU driver code outside this header supplies register access helpers, bitfield helper macros, lock/ordering rules, polling loops, and hardware generation conditionals.

## Risks

- The chunk starts and ends mid-family. A per-file summary must merge with neighboring chunks to avoid treating `DAGB0` and `MMVM_CONTEXT7_CNTL` as complete families here.
- Many fields have side effects when written even though the header exposes them as plain masks. Clear, invalidate, force, update, power-transition, and register-engine execute bits need careful handling in callers.
- Repeated register layouts invite copy/paste or generated-code drift. Context 0-6 have identical layout in this chunk, while context 7 is truncated by the chunk boundary.
- Address fields split low/high page numbers. Callers must combine low/high masks with the correct address granularity and register offsets from other headers.
- Several reserved and debug-looking fields are exposed as masks. Downstream code should avoid writing reserved bits unless hardware programming docs explicitly require it.
- Performance counter result-control masks differ slightly by family, such as counter-select width, so consumers should not blindly reuse one family's mask for another.

## Unresolved Cross-Chunk References

- `DAGB0_PERFCOUNTER0_CFG`, DAGB0 FIFO/busy/credit status, and earlier DAGB0 control fields precede line 2365 and are needed for a complete DAGB0 description.
- Remaining `MMVM_CONTEXT7_CNTL` masks and subsequent context registers follow line 4744.
- VM invalidation engine semaphore/request/ack/address-range registers appear later in the file and are needed to fully understand `MMVM_INVALIDATE_CNTL` and wait-for-idle/clear-on-invalidate flows.
- System aperture, default address, and L1 TLB control registers appear later and are needed to complete VM address translation setup semantics.
- Register address definitions and driver call sites are outside this header; this chunk cannot determine which fields are read-only, write-only, write-one-to-clear, or reserved beyond their field names.
