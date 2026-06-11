## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`

This chunk is a register-offset catalog for the AMD GC 9.2.1 graphics IP. It is pure preprocessor data: `#define` names map hardware registers or indexed-register addresses to numeric offsets, with `*_BASE_IDX` companions and visible `addressBlock` / `base address` comments partitioning the MMIO space. In this partial view, the file covers command processor, graphics pipeline, tracing/debug, GDS, performance-monitoring, RLC/power-management, virtualization, and indirect-indexed register blocks.

Important symbol groups visible here:
- `mmCP_*`: command processor / microcode / indirect-buffer programming. Examples include CE/IB base+size registers (`mmCP_CE_IB1_BASE_LO`, `mmCP_IB2_BUFSZ`), completion/status (`mmCP_PFP_COMPLETION_STATUS`, `mmCP_CE_COMPLETION_STATUS`), metadata bases, coherency control, and hypervisor/microcode load registers (`mmCP_HYP_*`, `mmCP_PFP_UCODE_*`, `mmCP_ME_RAM_*`, `mmCP_MEC_ME*_UCODE_*`).
- Graphics pipeline state: `mmVGT_*`, `mmWD_*`, `mmIA_*`, `mmPA_*`, `mmDB_*`, `mmSPI_*`, `mmSQ_THREAD_TRACE_*`, `mmSQC_*`, `mmTA_*`. These offsets back primitive setup, draw/index state, streamout, thread trace, occlusion/z counters, and shader interface control.
- Perf counter result blocks (`gc_perfddec`, `gc_utcl2_*pfc*ntrdec`): `*_PERFCOUNTER*_LO/HI` pairs for many sub-blocks (`GRBM`, `WD`, `IA`, `VGT`, `PA_SC`, `SPI`, `SQ`, `SX`, `GDS`, `TA`, `TD`, `TCP`, `TCC`, `CB`, `DB`, `RLC`, `RMI`, `ATC_L2`, `MC_VM_L2`).
- Perf counter select/control blocks (`gc_perfsdec`, `gc_utcl2_*cntldec`): `*_SELECT`, `*_SELECT1`, global perfmon control, SPM ring/config registers, and result-control registers. This is the programming side paired with the result registers above.
- `mmRLC_*`: runlist/controller and power-gating domain control, timers, SMU handshake, clock counters, SPM, SRM, UTCL1/UTCL2, virtualization scheduling, semaphores, and scratch registers.
- `mmCGTS_*`, `mmCGTT_*`, `mmSQ_POWER_THROTTLE*`, `mm*_CGTT_*`: clock-gating / throttling / per-CU power-control registers in `gc_pwrdec` and `gc_ea_pwrdec`.
- Virtualization / shared-VM / ATS / IOMMU: `mmMC_VM_FB_SIZE_OFFSET_VF*`, `mmVM_IOMMU_*`, `mmVM_PCIE_ATS_CNTL*`, `mmMC_SHARED_ACTIVE_FCN_ID`, plus `mmRLC_GPU_IOV_*` scheduling and VF control.
- Indexed-register spaces: `ixGC_CAC_*`, `ixSE_CAC_*`, `ixSQ_*`, `ixDIDT_*`. These are not normal `mm` offsets; they are indirect-index addresses for CAC, shader debug/wave inspection, and DIDT throttling/stall tuning.

Dependencies and integration role:
- This header depends on surrounding driver code to perform actual MMIO or indexed-register access; no accessors or bitfields are defined here.
- It is part of the low-level hardware ABI for this ASIC generation: driver logic, firmware loaders, perf tooling, tracing, virtualization, and power-management code all need these exact numeric offsets.
- The visible `addressBlock` segmentation implies consumers must combine block base addresses with these per-block offsets correctly.

Risks:
- The file is offset-only. Safe use requires matching field/mask definitions elsewhere; writing raw values from this file alone would be error-prone.
- There are deliberate aliases sharing offsets, especially in hypervisor/non-hypervisor microcode registers (`mmCP_HYP_*` and non-`HYP` names at the same address). Consumers must choose the semantically correct alias.
- Many registers come in low/high 64-bit halves, select/result pairs, or per-instance arrays (`VF0..VF15`, `CU0..CU15`, `PERFCOUNTER0..15`); off-by-one and pairing mistakes are easy.
- `*_BASE_IDX` is uniformly `1` in this chunk, suggesting a fixed register bank/index convention; misuse of the surrounding addressing model would silently target the wrong block.

Study notes:
- Read this header as a machine-generated register map, not handwritten logic.
- The chunk starts mid-file and ends mid-`didtind`; treat it as incomplete coverage of the ASIC.
- A useful way to study it is by block family: CP submission/microcode, draw pipeline state, perf result vs perf select/control, RLC/power, virtualization, then indexed debug/throttle spaces.
