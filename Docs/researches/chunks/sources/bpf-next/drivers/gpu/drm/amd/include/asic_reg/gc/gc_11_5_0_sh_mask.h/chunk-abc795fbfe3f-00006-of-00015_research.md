## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMD GPU register field mask header for GC 11.5.0. It defines C preprocessor constants for bit shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion is entirely register metadata: no functions, structs, includes, or executable logic appear here.

Purpose: provide symbolic bitfield definitions for low-level driver code that reads, writes, or composes GPU register values. The chunk covers command processor, queue, interrupt, debug, context-save, doorbell, DMA watchpoint, shader processor interface, compute HQD, TCP watch, and GDS VMID allocation fields.

Important visible register groups:

- CP/CPC/CPF/CPG control and status: `CP_CPC_DEBUG`, `CP_PQ_WPTR_POLL_CNTL`, `CP_GFX_QUEUE_INDEX`, `CP_CONTEXT_CNTL`, `CP_SD_CNTL`, `CP_SOFT_RESET_CNTL`, `CPF_GCR_CNTL`.
- Interrupt enables/status for ME1/ME2 pipes and CPC: `CP_ME{1,2}_PIPE{0..3}_INT_CNTL`, matching `_INT_STATUS`, plus `CPC_INT_CNTL` and `CPC_INT_STATUS`.
- ECC/EDC handling: `GB_EDC_MODE`, `CC_GC_EDC_CONFIG`, `CP_MEC{1,2}_F32_INT_DIS`, `CP_HQD_ERROR`.
- Queue and ring state: `CP_GFX_HQD_*`, `CP_HQD_*`, `CP_RB_*`, `CP_HQD_PQ_*`, `CP_HQD_IB_*`, `CP_HQD_EOP_*`.
- Doorbell and write-pointer plumbing: `CP_RB_DOORBELL_CONTROL`, `CP_RB_DOORBELL_CLEAR`, `CP_HQD_PQ_DOORBELL_CONTROL`, `CP_PQ_STATUS`.
- Context save/suspend/preempt: `CPC_SUSPEND_*`, `CP_SUSPEND_*`, `CP_VMID_PREEMPT`, `CP_VMID_STATUS`, `CP_HQD_CTX_SAVE_*`, `CP_HQD_SUSPEND_*`.
- Debug/watchpoint support: `CP_DMA_WATCH{0..3}_*`, `CP_DMA_WATCH_STAT*`, `TCP_WATCH{0..3}_*`.
- Shader/dispatch arbitration: `SPI_ARB_PRIORITY`, `SPI_ARB_CYCLES_*`, `SPI_WCL_PIPE_PERCENT_*`, `SPI_GDBG_PER_VMID_CNTL`, `SPI_COMPUTE_WF_CTX_SAVE`.
- GDS partitioning: repeated `GDS_VMID{0..15}_BASE`, `GDS_VMID{0..15}_SIZE`, `GDS_GWS_VMID{0..15}`, and beginning of `GDS_OA_VMID*`.

Dependencies are implicit C preprocessor usage only. The constants are intended to be consumed by register access helpers elsewhere; this chunk does not define those helpers. Field composition likely depends on applying masks after shifting values into place, but no helper macro is visible here.

Integration role: this header is hardware ABI-adjacent. These numeric constants encode the register layout contract between the AMDGPU DRM driver and GC 11.5.0 hardware/firmware. Driver code using these names can avoid hard-coded bit positions when configuring queues, interrupts, VMIDs, doorbells, context save areas, and debug/watch facilities.

Risks and cautions:

- This is partial: the chunk starts mid-entry at `ECC_FIRSTOCCURRENCE_RING1`, so surrounding register comments or guard context are not visible.
- Many register families are repeated with near-identical layouts across ME, pipe, watchpoint, VMID, or queue index; copy/paste edits would be high risk.
- Some fields include reserved or unused masks; writing those bits without hardware guidance can be unsafe.
- Address fields often start at aligned bit positions such as `0x2`, `0x3`, `0x6`, `0x7`, or `0xc`, meaning callers must pass appropriately aligned addresses.
- Several masks use high bits such as `0x80000000L`; consumers must avoid signedness surprises when combining values in C.
- Similar names can refer to distinct blocks, e.g. `CP_GFX_HQD_*` vs `CP_HQD_*`, and `CP_HQD_HQ_STATUS0` appears in compute-HQD context with a different field set than the earlier GFX HQ status naming.

Study notes: read this file as a register schema, not hand-written logic. The useful unit is a register block plus its fields. For driver work, map each runtime operation to the register family it touches: queue setup uses HQD/PQ/IB/EOP fields, interrupt setup uses `_INT_CNTL`, fault reporting uses `_ERROR` and `UTCL1_STATUS`, and resource partitioning uses VMID/GDS fields.
