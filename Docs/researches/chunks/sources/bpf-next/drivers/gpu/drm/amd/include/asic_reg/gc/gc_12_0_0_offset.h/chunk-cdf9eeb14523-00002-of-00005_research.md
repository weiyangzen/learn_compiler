## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 12.0.0. It contains only preprocessor constants mapping symbolic register names to numeric offsets plus companion `_BASE_IDX` constants used to select the register aperture/base index.

Important visible symbol groups:

- Power/throttle/CAC registers: `regPWRBRK_*`, `regDIDT_*`, `regGC_EDC_*`, `regGC_CAC_WEIGHT_*`, `regGC_CAC_IND_INDEX/DATA`.
- EA/SDP blocks: `regGC_EA_CPWD_*` and `regGC_EA_SE_*` define arbitration, priority, credits, reserves, backdoor credit controls, and enable registers.
- GCVM/GCMC virtual memory blocks: `regGCMC_VM_*`, `regGCVM_L2_*`, `regGCVM_CONTEXT*_CNTL`, invalidation request/ack/semaphore registers, page-table base/start/end address pairs, protection fault status/address/default registers, IOMMU/translation-assist controls.
- CP command processor blocks: `regCP_*`, `regCPC_*`, `regCPF_*`, `regCPG_*`, including ring buffer base/control/read/write pointers, doorbell ranges, interrupts, VMID/preemption, queue/HQD/MQD state, DMA watch registers, soft reset, debug/status, and graphics HQD controls.
- PF/VF and PF-only virtualization-visible controls: `regCP_UNMAPPED_QUEUE0..63`, `regCP_UNMAPPED_DOORBELL`, `regGRBM_GFX_CNTL`, `regCP_DFY_*`, `regGCR_*`.
- User/config graphics command registers: draw/index/dispatch state such as `regVGT_*`, `regGE_*`, `regCP_INDEX_*`, `regCP_DRAW_INDX_INDR_ADDR*`, `regCP_DISPATCH_INDR_ADDR*`.
- MES/RS64 firmware-visible registers: `regCP_MES_*` and start of `regCP_MEC_*`, including program counters, interrupt vectors, machine CSRs, timers, local aperture/scratch mappings, doorbell controls, and data-cache apertures.

Dependencies are implicit: this header provides constants to C code or other headers in the AMDGPU driver that perform MMIO register access. The visible code has no functions, types, includes, or runtime logic. Comments identify hardware `addressBlock` names and base addresses, which are important context for tooling or driver code that groups offsets by hardware block.

Integration role: these macros are ABI/binary-tooling-relevant because incorrect offsets can make the kernel driver read/write the wrong hardware register. `_BASE_IDX` values distinguish register address spaces; visible values are mostly `0` for lower/base blocks and `1` for config/perf/uconfig-style spaces. Several aliases intentionally share offsets, such as `regCP_RB0_BASE`/`regCP_RB_BASE`, `regCP_RINGID`/`regCP_CP_PIPEID`, `regCP_HQD_DMA_OFFLOAD`/`regCP_HQD_OFFLOAD`, and `regCP_MES_INTR_ROUTINE_START`/`regCP_MES_MTVEC_LO`.

Risks: hand-editing is high risk because constants are dense, repetitive, and hardware-specific. Alias collisions may be intentional, so duplicate numeric values are not automatically errors. The chunk begins and ends mid-file, so header guards, includes, earlier/later register ranges, and bitfield definitions are not visible here.

Study notes: read this as a register map, not driver behavior. Track each macro by three facts: symbolic name, numeric offset, and `_BASE_IDX`. For VM work, focus on `GCVM_CONTEXT*`, invalidation, page-table, protection-fault, and IOMMU/translation-assist registers. For scheduling/queue work, focus on `CP_RB*`, `CP_HQD*`, `CP_GFX_HQD*`, `CP_MQD*`, doorbell, and MES/RS64 registers.
