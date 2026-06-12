# Chunk Research: chunk_b39b7f023a2b_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_sh_mask.h`
Line range: 2368-4846

## Scope

This chunk is a generated AMDGPU MMHUB 3.0.1 register shift/mask header slice. It defines preprocessor constants for register bitfield shifts and masks; it contains no functions, structs, variables, runtime branches, or executable initialization. The API surface is the set of `#define` constants consumed by C code that reads, writes, or composes MMHUB register values.

Within this range there are 2,123 `#define` entries: 1,061 `__SHIFT` definitions and 1,062 mask definitions. The count differs by one because the chunk begins after the first part of `DAGB0_SDP_PRIORITY_OVERRIDE`, so its masks are present here while the initial shift definitions/comment are partly in the previous chunk.

## API Surface

The macro API follows the consistent generated form:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the register mask for that field.
- Full-register low/high address payload fields commonly use mask `0xFFFFFFFFL` for low 32-bit words and small high-word masks such as `0x0000000FL`.
- Boolean control/status fields are single-bit masks; packed selectors, client IDs, VMIDs, counters, credit limits, and virtual-channel fields use multi-bit masks.

Major register families in this chunk:

- Lines 2368-2677: tail of the DAGB0 SDP block, starting inside `DAGB0_SDP_PRIORITY_OVERRIDE`, then defining SDP read/write priorities, client-to-SDP virtual-channel maps, enable, credit/tag/vcc/vcd reserves, error status, request controls, AON/misc controls, arbitration controls, clock-gating timing, and latency sampling.
- Lines 2678-3432: `addressBlock: mmhub_pctldec`, defining PCTL power/deep-sleep controls, deepsleep override/ignore controls, slice 0/1 busy and deepsleep allowance fields, UTCL2/slice miscellaneous controls, RENG execution/RAM access controls, STCTRL register-save ranges/exclusion sets, status fields, PCTL performance counters, and reserved PCTL registers.
- Lines 3433-3491: `addressBlock: mmhub_l1tlb_mmutcl1pfdec`, defining `MMMC_VM_MX_L1_TLB0_STATUS` through `MMMC_VM_MX_L1_TLB7_STATUS` fields for CAM/LFIFO/RFIFO/credit availability status.
- Lines 3492-3562: `addressBlock: mmhub_l1tlb_mmutcl1pldec` and `mmhub_l1tlb_mmutcl1prdec`, defining L1 performance counter configuration/result controls and low/high result read fields.
- Lines 3563-4559: `addressBlock: mmhub_l1tlb_mmvmtlspfdec`, defining TLS0 control fields, 38 replicated TLS0 control entries, 38 start-address low/high pairs, 38 end-address low/high pairs, invalidate stream/request-pending fields, TLS0 protection fault status/address fields, MMVM L2 SAW controls, SAW context 0 page-table controls and bounds, context-disable fields, SAW pipe busy status, and TLS0 IOMMU fault status/address fields.
- Lines 4560-4701: `addressBlock: mmhub_mmutcl2_mmatcl2dec`, defining MM ATC L2 cache controls, cache data access fields, status/status2, miscellaneous clock-gating controls, memory power light-sleep timing, CGTT clock control, and SDP port clock-enable/receiver fields.
- Lines 4702-4846: start of `addressBlock: mmhub_mmutcl2_mmvml2pfdec`, defining MMVM L2 cache controls, invalidation controls, cache update/status fields, dummy-page fault controls and addresses, invalidate register behavior, L2 protection-fault control defaults, and the beginning of `MMVM_L2_PROTECTION_FAULT_CNTL2`.

## Control Flow

There is no runtime control flow in this chunk. Any control behavior is implicit in the hardware fields named by the macros:

- SDP request flow fields configure priority override, virtual-channel mapping, tag/credit reservation, bandwidth/latency sampling, arbitration, and error handling.
- PCTL fields configure MMHUB power-controller behavior such as deepsleep, idle/busy detection, register save/restore ranges, and register-engine execution.
- L1 TLB fields expose per-TLB status, translation stream windows, invalidation request state, and protection/IOMMU fault capture.
- L2 ATC/MMVM fields configure cache behavior, invalidation, page-walk/cache status, fault policy, and fault reporting.

Drivers using these macros are expected to perform the actual read-modify-write sequences, polling, and interrupt/error handling elsewhere.

## State

This header owns no in-memory state. It describes MMIO register state external to the C program:

- DAGB0 SDP state includes enable bits, priorities, VC maps, credits/reserves, error latches, request override policy, arbitration policy, clock gating, and sampled latency metadata.
- PCTL state includes deep-sleep eligibility/override, per-slice busy/allow bits, save/restore register windows, status flags, and performance counter state.
- L1 TLB/TLS0 state includes TLB FIFO/CAM status, many stream-control slots, stream start/end ranges, invalidation state, and fault-capture addresses/status.
- MMVM L2 SAW state includes page-table base/start/end bounds, context enable/disable policy, VMID selection, pipe busy state, and control/status fields for address walking.
- ATC/MMVM L2 state includes cache enable/invalidation/update knobs, clock/memory power state, dummy-page fault configuration, and protection-fault default/interrupt/crash policy.

Because these are bit definitions for hardware registers, incorrect values can directly change GPU memory translation, cache invalidation, power gating, fault routing, and interrupt behavior.

## Dependencies

This chunk depends on the surrounding generated header contract:

- Consumers need the corresponding register offset/address header for MMHUB 3.0.1; this file only supplies field shifts and masks, not register addresses.
- Consumers usually combine these constants with common AMDGPU register helpers/macros for setting or extracting fields, such as read-modify-write wrappers and field-preparation helpers outside this chunk.
- The names and bit positions must match the hardware register specification for MMHUB 3.0.1. They are not self-validating.
- The repeated TLS0 start/end address and control-slot definitions imply external code may index conceptually across stream IDs 0-37, but this header provides only expanded per-register macros.

No local include, type, enum, or function dependency is introduced inside this line range.

## Risks

- Chunk-boundary incompleteness: line 2368 starts mid-register for `DAGB0_SDP_PRIORITY_OVERRIDE`, so a reader of only this chunk sees the later shift fields and all masks but not the register comment or earlier shift fields.
- Chunk-boundary incompleteness: line 4846 ends before the remaining masks for `MMVM_L2_PROTECTION_FAULT_CNTL2`; the following chunk is required for the complete register definition.
- Generated-header drift risk: any manual edit to a shift or mask can silently corrupt register programming because the compiler cannot infer whether bit positions match silicon.
- Pairing risk: every `__SHIFT` must be used with the matching `_MASK` from the same register and field. The file has many repeated field names such as `ENABLE`, `RESERVE`, `ADDR_LO32`, `ADDR_HI32`, and `CNTL*`, so copy/paste mistakes are plausible.
- Width/sign risk: masks use `L` suffix constants. On normal kernel build targets this is expected, but consumers must avoid narrow intermediate types when combining high-bit masks such as `0x80000000L`.
- Hardware sequencing risk: invalidation, fault-clear, power-gating, and clock-gating fields are only constants here. Safe ordering, polling for idle/busy status, and write-one-to-clear semantics must be handled by code outside this chunk.
- Replication risk: the TLS0 stream definitions for IDs 0-37 are expanded manually by generation. Missing or off-by-one generated entries would affect stream aperture and invalidation handling, but this chunk itself contains no generator metadata to validate the sequence.

## Unresolved Cross-Chunk References

- `DAGB0_SDP_PRIORITY_OVERRIDE` begins in the previous chunk. The earlier `OVERRIDE0_*` shift definitions and the register comment are outside this range; this chunk resumes at `OVERRIDE0_ENABLE_DRAM_WR__SHIFT` and continues through all masks.
- `DAGB0` definitions before line 2368 include preceding performance counter, reserve, and bandwidth-control context needed for a complete DAGB0 register map.
- `MMVM_L2_PROTECTION_FAULT_CNTL2` continues after line 4846. This chunk includes shifts for `CLIENT_ID_PRT_FAULT_INTERRUPT`, `OTHER_CLIENT_ID_PRT_FAULT_INTERRUPT`, `ACTIVE_PAGE_MIGRATION_PTE`, `ACTIVE_PAGE_MIGRATION_PTE_READ_RETRY`, and `ENABLE_RETRY_FAULT_INTERRUPT`, plus the first masks through `ACTIVE_PAGE_MIGRATION_PTE_MASK`; remaining masks are outside this chunk.
- Subsequent `MMVM_L2_PROTECTION_FAULT_*` status/address/default/identity aperture definitions visible just after this range are not part of this chunk but are needed to understand the full L2 protection-fault reporting block.
