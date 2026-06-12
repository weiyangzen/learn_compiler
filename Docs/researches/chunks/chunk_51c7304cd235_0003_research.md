# Chunk Research: chunk_51c7304cd235_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`
Line range: 4722-7199

## Scope

This chunk is a middle slice of the generated AMD MMHUB 2.3.0 register field mask header. It contains C preprocessor constants only: no functions, structs, enums, storage objects, include directives, conditionals, or executable statements are visible in this range.

The API pattern is the generated AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the field low bit and `REGISTER__FIELD_MASK` gives the packed mask. These constants are meant to be paired with the matching MMHUB register offset header and AMDGPU register helpers such as token-pasted field setters/getters.

## APIs And Data Defined

The chunk exports bitfield metadata for several MMHUB blocks.

`MMEA0` fields continue from the previous chunk and cover performance counters, error-detection/correction, data scrambling or DSM controls, clock gating, error status, priority override, address decode selection, and always-on link manager fields. The notable groups are:

- `MMEA0_PERFCOUNTER_LO/HI`, `MMEA0_PERFCOUNTER0_CFG`, `MMEA0_PERFCOUNTER1_CFG`, and `MMEA0_PERFCOUNTER_RSLT_CNTL`, with event selection, mode, enable, clear, start/stop trigger, and saturation-control fields.
- `MMEA0_EDC_CNT`, `MMEA0_EDC_CNT2`, and `MMEA0_EDC_CNT3`, which expose compact 2-bit counters for SEC/DED/SED events across DRAM read/write, IO read/write, GMI read/write, tag, command, data, page, and MAM memories.
- `MMEA0_DSM_CNTL`, `MMEA0_DSM_CNTLA`, `MMEA0_DSM_CNTLB`, `MMEA0_DSM_CNTL2`, `MMEA0_DSM_CNTL2A`, and `MMEA0_DSM_CNTL2B`, which define per-memory DSM irritator data, single-write enables, read enables, ECC data selection, and write-enable fields.
- `MMEA0_CGTT_CLK_CTRL`, `MMEA0_EDC_MODE`, `MMEA0_ERR_STATUS`, `MMEA0_MISC2`, `MMEA0_ADDRDEC_SELECT`, `MMEA0_SDP_PRIORITY_OVERRIDE`, and `MMEA0_MISC_AON`.

The `mmhub_pctldec` address block starts at line 5135. It defines power-control and register-save metadata:

- `PCTL_CTRL`, deep-sleep control registers, and ignore/override registers for `DS0` through `DS16`, `DS_ATHUB`, and `ALLIPS`.
- Slice-level controls for two slices: DAGB read/write busy configs, deep-sleep allow masks, misc controls, register-engine execute/index/data registers, and save/exclude ranges.
- UTCL2, slice0, and slice1 save-range/exclusion registers, each using 16-bit base/limit or exclusion subfields.
- `PCTL_STATUS`, `PCTL_PERFCOUNTER*`, and generic reserved-register field layouts.

The L1 TLB and L1 performance blocks define:

- `MMMC_VM_MX_L1_TLB0_STATUS` through `MMMC_VM_MX_L1_TLB7_STATUS`, each with `BUSY` and `FOUND_PARITY_ERRORS`.
- `MMMC_VM_MX_L1_PERFCOUNTER0_CFG` through `3_CFG`, result control, and low/high counter fields.

The `mmhub_l1tlb_mmvmtlspfdec` block defines TLS0 prefetch and address-window controls:

- `MMMC_VM_MX_L1_TLS0_CNTL` and `MMMC_VM_MX_L1_TLS0_CNTL0` through `CNTL37`. Each numbered entry has a `REQ_STREAM_ID`, `EN`, and `PREFETCH_DONE` field.
- `MMMC_VM_MX_L1_TLS0_START_ADDR0` through `37` and `END_ADDR0` through `37`, split into `LO32` and `HI32` macros with 32-bit low and 4-bit high address fragments.
- TLS0 invalidate-stream and pending-bit registers, protection fault status/address registers, and IOMMU fault status/GVADDR fields.
- `MMVM_L2_SAW_*` controls for L2 cache behavior, invalidation, SAW context0 page-table setup, context disable masks, and pipe busy status.

The `mmhub_mmutcl2_mmatcl2dec` block defines MM ATC L2 controls and status fields: cache enable/endian/tag/LRU controls, invalidate controls, cache-data access fields, cache sizing/force-miss controls, status/parity fields, clock and memory light-sleep controls, and SDP port clock-enable handshakes.

The `mmhub_mmutcl2_mmvml2pfdec` block begins at line 7079 and defines the start of MMVM L2 controls: L2 cache setup, invalidation, cache sizing/update modes, status/parity fields, dummy page fault address/control, invalidate throttling, and the first part of `MMVM_L2_PROTECTION_FAULT_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map ordering by address block and register name.

Consumer control flow is indirect:

1. MMHUB driver code includes the matching offset and mask headers.
2. Callers use the visible `*_SHIFT` and `*_MASK` macros with register access helpers to construct or decode 32-bit MMIO values.
3. Hardware side effects occur when those constructed values are written to MMHUB registers, not when this header is compiled.

Several visible fields imply required consumer sequencing even though the sequence is not implemented here. Examples include waiting on `BUSY` or `PREFETCH_DONE` status bits, using `CLEAR_*` bits before allowing subsequent fault-address updates, pairing invalidation request/pending fields, and avoiding power/deep-sleep transitions while register-engine or L2/TLB status bits report active work.

## State And Data Effects

This chunk has no local mutable state. It does not read memory, write memory, touch MMIO, take locks, or allocate resources.

The constants describe mutable hardware state in MMHUB:

- Performance-counter state for MMEA0, PCTL, and L1 can be selected, enabled, cleared, started, stopped, and read through low/high counter fields.
- Error state includes EDC counters, parity flags, fault status fields, fatal/non-fatal status controls, and crash/interrupt enable fields.
- Power and clock state includes PCTL deep-sleep masks and overrides, clock-gating delays/overrides, memory light-sleep setup/hold fields, and request-blocking/status bits.
- Address-translation state includes L1 TLB busy/parity status, TLS0 stream prefetch windows, L2 cache and PDE/PTE cache controls, SAW context0 page-table base/start/end values, context disable masks, and invalidate controls.
- Priority and routing state includes SDP priority override entries, IO read/write priority, address decode channel selection, GMI/DRAM GECC enables, and SDP port clock-enable/receive fields.

Errors in these constants would not corrupt local software memory in this file, but they can silently misprogram hardware registers in consumers.

## Dependencies

- The matching offset header for this generated mask header supplies register addresses and base indices. This chunk only supplies field layout metadata.
- AMDGPU MMHUB, GFXHUB, VM, reset, power-management, and diagnostics code can depend on these macro names through helper macros that paste `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The file is generated ASIC contract data for MMHUB 2.3.0. Similar macro families exist for other MMHUB generations, but the numeric masks and fields in this chunk should be treated as hardware-specific.
- The repeated instance families are part of the public macro surface: `DS0`-`DS16`, slice0/slice1, TLB0-TLB7, perfcounter0-3, TLS0 stream slots 0-37, and address-window start/end pairs.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can set, clear, or preserve the wrong MMIO field while compiling cleanly.
- Macro spelling is an API. Renaming a register or field macro can break token-pasting helpers or generated tables even when the numeric value is unchanged.
- Repeated blocks must stay instance-aligned. The TLS0 `CNTL`, `START_ADDR`, and `END_ADDR` families have 38 numbered slots; an off-by-one copy error would target the wrong stream prefetch window.
- Low/high address halves must be paired correctly. `LO32` fields carry 32-bit payloads and `HI32` fields carry 4-bit high fragments for TLS0, SAW context0 page tables, dummy page faults, and fault addresses.
- Status and control bits share some register families. Consumers must distinguish write-one/clear-style fields such as `CLEAR_*` from persistent enable/mode fields; the header does not encode access type.
- Some fields span large masks, including context-domain busy masks, context-disable masks, full 32-bit address/payload fields, and parity-info fields. Generic narrow-field assumptions are unsafe.
- Manual edits risk divergence from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of `MMEA0_PERFCOUNTER_LO`: line 4721 contains `MMEA0_PERFCOUNTER_LO__COUNTER_LO__SHIFT`, while line 4722 in this chunk contains only the matching mask.
- The earlier part of the `MMEA0` address block, including the block heading and latency-sampling fields immediately before `MMEA0_PERFCOUNTER_LO`, is outside this chunk.
- The chunk ends in the middle of `MMVM_L2_PROTECTION_FAULT_CNTL`. Lines after 7199 contain the remaining masks, including default protection-fault enables, `CLIENT_ID_NO_RETRY_FAULT_INTERRUPT_MASK`, `OTHER_CLIENT_ID_NO_RETRY_FAULT_INTERRUPT_MASK`, and crash-on-fault masks.
- The full file include guard, preceding MMHUB blocks, following MMHUB blocks, and final `#endif` are outside this chunk.
- Absolute MMIO offsets, base indices, reset values, access permissions, and register programming sequences are not present in this mask header slice and must be resolved from adjacent generated headers and consuming driver code.
