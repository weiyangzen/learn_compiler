# Chunk Research: chunk_24801aeb7a48_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`

Line range: 4755-6943

## Scope

This chunk is the final portion of a generated AMD MMHUB 4.1.0 register shift/mask header. It contains only C preprocessor constants: every visible API is a `#define` for a register field shift or register field mask, and the file closes the include guard with `#endif` at line 6943. There are no functions, structs, enums, inline helpers, conditionals, runtime branches, storage definitions, or direct hardware accesses in this chunk.

The chunk begins in the middle of the `MMVM_L2_MM_GROUP_RT_CLASSES` register family with masks for groups 29-31 only. The corresponding register comment and shifts for groups 0-28 are outside this chunk.

## APIs And Exported Constants

The exported surface is a large set of compile-time macros following the generated naming scheme:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field, generally as a `...L` long integer literal.

Major visible macro groups are:

- `MMVM_L2_BANK_SELECT_RESERVED_CID` and `MMVM_L2_BANK_SELECT_RESERVED_CID2`: read/write client ID, enable, invalidation mode, private invalidation, and fragment-size fields for reserved L2 bank selection client IDs.
- `MMVM_L2_CACHE_PARITY_CNTL`: parity-check enables and forced parity mismatch injection controls for 4K PTE, bigK PTE, and PDE caches, including forced bank/cache/associativity selectors.
- `MMVM_L2_CGTT_CLK_CTRL`, `MMVM_L2_CGTT_BUSY_CTRL`, and `MMVM_L2_CNTL5`: L2 clock-gating timing, low-power disable/override, walker priority, PDE fetch allocation/MTYPE controls, fine-grain clock-gating overrides, and ATC invalidation request behavior.
- `MMVM_L2_GCR_CNTL`, `MMVM_L2_PTE_CACHE_DUMP_CNTL`, `MMVM_L2_PTE_CACHE_DUMP_READ`, and `MMVM_L2_BANK_SELECT_MASKS`: GCR enable/client ID, PTE cache dump addressing/readout, and bank select masks.
- Credit-safety registers for UTCL2 and VML2 paths: `MMUTCL2_CREDIT_SAFETY_GROUP_RET_CDC`, `MMUTCL2_CREDIT_SAFETY_GROUP_CLIENTS_INVREQ_CDC`, `MMUTCL2_CREDIT_SAFETY_GROUP_CLIENTS_INVREQ_NOCDC`, `MMVML2_CREDIT_SAFETY_IH_FAULT_INTERRUPT`, and `MMVML2_WALKER_CREDIT_SAFETY_FETCH_RDREQ`. Each uses a 10-bit `CREDITS` field and an `UPDATE` bit.
- Address block `mmhub_mmutcl2_mmvml2prdec`: low/high result registers for `MMMC_VM_L2_PERFCOUNTER` and `MMUTCL2_PERFCOUNTER`; high halves also contain `COMPARE_VALUE`.
- Address block `mmhub_mmutcl2_mmvml2pldec`: performance counter config families for eight `MMMC_VM_L2_PERFCOUNTER[0-7]_CFG` counters and four `MMUTCL2_PERFCOUNTER[0-3]_CFG` counters, plus result-control registers. Config fields include `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR`; result-control fields include selected counter, start/stop triggers, enable-any, clear-all, and stop-on-saturate.
- Address block `mmhub_mmutcl2_mmvmsharedvcdec`: framebuffer, AGP, and system aperture boundaries plus `MMMC_VM_MX_L1_TLB_CNTL` fields for L1 TLB enable, system access mode, unmapped aperture behavior, advanced driver model, ECO bits, and memory type.
- Address block `mmhub_mmutcl2_mmvml2vcdec`: the largest group in this chunk, defining VM context controls, context disable bits, invalidate-engine semaphore/request/ack/range fields, page table base/start/end registers, and per-PF/VF PTE cache fragment sizes.
- Address block `mmhub_mmutcl2_mmvml2pspdec`: translation bypass by VMID, GPU-host translation enable, GPUVA VMID translation assist, IOMMU enable/performance optimization, translation-fault default physical page behavior, and VSCH power status.

## Control Flow

There is no executable control flow. The practical control behavior is encoded indirectly by bitfield definitions that other driver code can compose into MMIO register values:

- Context configuration repeats for contexts 0-15. Each `MMVM_CONTEXT<n>_CNTL` defines enables for the context, page table depth/block size, retry policy, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, execute, and secure protection faults.
- `MMVM_CONTEXTS_DISABLE` provides one bit per VM context, letting users of this header disable contexts 0-15 through a single maskable register.
- Invalidation control repeats for engines 0-17. Each engine has a one-bit semaphore, a request register selecting VMIDs and flush/invalidation types, an acknowledgement register, and low/high logical address range fields.
- Page table range programming repeats for contexts 0-15. Each context exposes base address low/high fields containing the page directory entry, plus start/end logical page number low/high fields.
- Performance counting has a typical configure/read/control flow: select events and modes through `*_PERFCOUNTER*_CFG`, enable or clear counters, read low/high result halves, and control result capture through `*_PERFCOUNTER_RSLT_CNTL`.

## State Model

This header does not own mutable software state. It describes hardware state layout for the MMHUB/MMUTCL2/MMVML2 register blocks. The state represented by the macros includes:

- L2 cache and TLB behavior: cache parity checking/injection, clock gating, walker priority, PTE cache fragment size, PTE cache dump selectors, and bank selection.
- VM translation context state: enable/disable bits, page table topology, fault retry and fault handling policy, page table base/start/end ranges, and per-context cache fragment sizing.
- Invalidation engine state: per-engine busy/semaphore bit, request VMID mask, flush type, specific L1/L2/PDE invalidation targets, protection-fault status clearing, request logging, 4K-only restriction, acknowledgement VMID mask, and invalidation address range.
- Aperture state: framebuffer, AGP, and system aperture base/top/logical-address fields.
- IOMMU/translation-assist state: VMID bypass and GPA-mode masks, GPU-host translation enable, IOMMU enable, performance optimization enable, translation fault default physical address and attributes, and VSCH powered-down status.
- Performance monitor state: event selection, range selection, mode, enable/clear, trigger selection, saturation behavior, and low/high counter values.

## Dependencies And Integration Points

No local `#include` directives or external symbols appear in this chunk. The only visible dependency is the file-level include guard closed at line 6943, whose opening is in an earlier chunk.

The macros are intended to be paired with register offset definitions from the corresponding MMHUB 4.1.0 offset header and with common AMDGPU register helper code that writes masked bitfields into MMIO registers. Consumers must supply the register addresses and use the `__SHIFT`/`_MASK` constants consistently. The repeated generated names imply integration with AMDGPU MMHUB, VM, GART, IOMMU, invalidation, and perf-counter setup paths, but the actual reads/writes are outside this chunk.

## Risks And Edge Cases

- Because this is generated register metadata, a single incorrect bit position or mask silently changes hardware programming. High-risk groups are VM context fault policy, invalidate requests, page table base/start/end ranges, and translation bypass/IOMMU controls.
- The repeated context and engine families are easy to update inconsistently. Contexts 0-15 and invalidate engines 0-17 should remain structurally identical unless the hardware specification deliberately differs.
- Address fields are split across low/high registers with different widths. Page table base fields are full 32-bit low/high values, but start/end high fields expose only 4 bits, and invalidate address-range high fields expose 5 bits. Consumer code must not assume all high halves are full-width.
- `MMVM_L2_CNTL5` exposes shifts for `UTCL2_ATC_INVREQ_REPEATER_FGCG_OFF` and `UTCL2_ONE_OUTSTANDING_ATC_INVREQ`, but this chunk only shows masks through `UTCL2_ATC_REQ_FGCG_OFF_MASK`. That could be a generated omission, an intentional reserved/unmasked field, or the remaining masks may be absent in the source. Consumers relying on those two shift names need to confirm whether masks exist elsewhere or must construct them manually.
- `MMVM_L2_MM_GROUP_RT_CLASSES` is partially visible at the chunk start, so research for this chunk cannot validate the full group-to-bit mapping for groups 0-28.
- The `L` suffix on masks may depend on platform `long` width in generic C expressions. Linux kernel code usually treats these as unsigned register constants through helper macros, but careless signed arithmetic around high-bit masks such as `0x80000000L` can be risky.

## Unresolved Cross-Chunk References

- The include guard opening, license, and any generator provenance comments are in earlier lines.
- `MMVM_L2_MM_GROUP_RT_CLASSES` starts before this chunk; only the final group masks are visible here.
- Related L2/MMUTCL2/MMVML2 register families before line 4755 likely define surrounding control registers that contextualize the cache, bank-select, credit-safety, and real-time-class fields.
- Register address macros are not present in this `_sh_mask.h` chunk and are expected in a companion offset header.
- Runtime users that apply these masks are outside this file, so actual sequencing requirements for page-table programming, invalidation requests, IOMMU enablement, and perf-counter reads cannot be confirmed from this chunk alone.
