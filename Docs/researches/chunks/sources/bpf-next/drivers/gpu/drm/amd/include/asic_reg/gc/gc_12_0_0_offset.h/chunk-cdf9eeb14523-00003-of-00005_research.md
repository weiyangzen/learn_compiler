## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`

This chunk is a generated AMD GPU register-offset header for the GC 12.0.0 IP block. It contains only C preprocessor `#define`s mapping symbolic register names to MMIO/register-space offsets, plus matching `*_BASE_IDX` constants that select the register base aperture/index. The visible region is a partial slice of the file, covering CP/MEC/RS64, cache/channel blocks, performance counters, RLC/RLCS, PSP/security-facing registers, IMU registers, and shader-engine registers.

Important symbol families include:

- `regCP_MEC_*`, `regCP_GFX_RS64_*`, `regCP_HYP_*`, `regCP_MES_*`: command processor, MEC/MES, RS64, instruction/data cache, microcode, interrupt, and aperture registers.
- `regGL2C_*`, `regGL2A_*`, `regCH*`: GL2 cache and channel/cache hierarchy controls, status, masks, invalidation, and performance counters.
- `reg*_PERFCOUNTER*_LO/HI`, `reg*_PERFCOUNTER*_SELECT*`, `regRLC_SPM_*`: performance-monitoring counters, selectors, streaming performance monitor ring/accumulator controls.
- `regRLC_*`, `regRLC_RLCS_*`: RLC firmware/control/status, power gating, clock counting, doorbells, semaphores, UTCL error/status, IMU messaging, SRM/GPM memory access, and RLCS decoder range.
- `regGDFLL_*`, `regGRTAVFS_*`, `regRTAVFS_*`, `regXVMIN_*`: voltage/frequency control-related register accessors.
- `regGRBMH_*`, `regPA_*`, `regSQ*`, `regSPI_*`, `regSX_*`: shader-engine, primitive assembly, shader queue, shader processor interpolator, and debug/status controls.
- `regGFX_IMU_*`: graphics IMU messaging, RAM access, bootloader, reset, and core-control registers.
- `regGC_EA_CPWD_SECURE_CTRL`, `regGRBM_SEC_CNTL`, `regRLC_REG_SEC_INT_STATUS`: security/PSP-facing register definitions.

The `addressBlock` comments group registers by hardware decoder block and give base addresses such as `0x33600`, `0x33800`, `0x34000`, `0x36000`, `0x3e000`, `0x3b000`, and shader-engine bases like `0x8180`, `0x8800`, `0x8c00`, `0x9000`. The macro offsets are not raw byte addresses in this visible style; they are register offsets used by AMDGPU register access helpers that combine offset and base index. Most CP/RLC/GC-wide registers use `BASE_IDX 1`, while shader-engine-local blocks use `BASE_IDX 0`.

Dependencies are implicit: driver C code includes this header together with matching shift/mask headers and AMDGPU register access macros. This file does not declare functions, structs, enums, or executable logic. Its integration role is ABI-like within the driver: these names are consumed by low-level initialization, firmware loading, power management, perf monitoring, interrupt handling, debug, and hardware bring-up code.

Risks are typical for generated register maps. A wrong offset or `BASE_IDX` can silently target the wrong hardware register, causing hangs, broken firmware loading, bad performance counter reads, incorrect power-gating behavior, or security/isolation failures. Alias definitions are visible, for example `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` both map to `0x5814`, and `regRLC_GPM_STAT` aliases `regRLC_RLCS_GPM_STAT`; consumers must know whether aliases are semantic compatibility names or distinct hardware views. The chunk starts and ends mid-file, so include guards, generation metadata, and adjacent register families are not visible here.

Study notes: read these macros as a hardware map, not as normal application configuration. The useful mental model is grouped decoder blocks plus repeated register patterns: `*_LO/HI` for 64-bit addresses/counters, `*_BASE/MASK/CNTL` for apertures, `*_SELECT/SELECT1` for performance event muxing, and `*_ADDR/DATA` pairs for indirect indexed access. For compiler or binary-tooling study, this file is relevant mainly as preprocessor-visible constants that affect compiled MMIO accesses; it has no control flow but strongly determines the binary’s hardware register transactions.
