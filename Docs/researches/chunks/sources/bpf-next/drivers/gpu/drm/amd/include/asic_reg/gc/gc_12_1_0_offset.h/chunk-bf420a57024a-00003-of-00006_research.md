## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`

This chunk is a generated-style AMDGPU register offset header for GC 12.1.0 hardware. It contains `#define` constants mapping symbolic register names to numeric register offsets, plus paired `*_BASE_IDX` macros indicating which register base table index consumers should use.

Important visible symbol groups:

- `regCP_GFX_RS64_*`: CP graphics RS64 control, interrupt, local/data-cache aperture, scratch, instruction base/mask, general-purpose registers, pending interrupt, perfcount, and exception status offsets.
- `regCH*` and `regGLARB*`: channel and global arbiter controls/status/credits, including clock-gating override and DRAM burst controls.
- `*_PERFCOUNTER*_LO/HI` and `*_PERFCOUNTER*_SELECT*`: performance counter data and selector registers for CPG, CPC, CPF, GRBM, GE, CHC, GLARB, RLC, GCR, CHA, and related blocks.
- `regRLC_SPM_*`: streaming performance monitor configuration, ring buffer pointers, mux selection, accumulator RAM/control, pause/status, trigger values, and user data registers.
- `regRLC_GPU_IOV_*`, `regRLC_HYP_*`, `regCP_HYP_*`: virtualization/hypervisor, VF enable/mask/status, SDMA status, semaphores, context ranges, firmware/microcode upload/checksum, and CP/RLC virtualized control paths.
- `regRLC_*`: large RLC control/status surface covering timers, interrupts, power/clock gating, doorbells, SRM, UTCL errors, shader profiling, residency counters, IH status, LX6/XT core state, SMU messaging, and IMU bootload registers.
- `regRLC_RLCS_*`: RLCS decoder/control/status, exception/fence/power state, IOV scheduling, interrupt info, IMU/RLC messaging, memory power control, FED status, and decoder range markers.
- `regGFX_IMU_*`: IMU message registers, RLC communication, scratch registers, timers, interrupt controller, clock/reset/power controls, RAM access, and bootloader/I-RAM access.
- Final visible block begins SE-side `regGRBMH_*` and `regGE_*`/`regCC_GC_SHADER_ARRAY_CONFIG`, with `BASE_IDX` changing to `0`.

Dependencies are purely preprocessor-level in this chunk: there are no functions, structs, includes, or runtime logic visible. Integration depends on other AMDGPU code including this header and using these symbolic offsets with MMIO/register accessor helpers. The `*_BASE_IDX` values are part of that integration contract; most visible CP/RLC/IMU/IOV blocks use base index `1`, while visible SE/GRBMH/PA registers use base index `0`.

Notable risks:

- This is hardware ABI data. Incorrect offsets or base indices can cause reads/writes to the wrong GPU register.
- Several names alias the same offset, such as `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR`, or `regCP_MES_IC_BASE_LO` and `regCP_MES_MIBASE_LO`; consumers must treat aliases as intentional hardware naming, not duplicate definitions to consolidate casually.
- Address block comments include byte-like base addresses, while macros define smaller register offset values; consumers must not mix the comment base address arithmetic with existing accessor conventions without checking the surrounding driver model.
- The chunk starts mid-file and ends mid-symbol, so header guards, includes, earlier blocks, and later definitions are not visible here.

Study notes: read this file as a register map, not hand-authored control flow. The useful way to navigate it is by block comments and prefix families (`CP_GFX_RS64`, `RLC_SPM`, `RLC_RLCS`, `GFX_IMU`, etc.). For debugging register access, verify both the symbolic offset and the paired `BASE_IDX`, and watch for aliased names where different driver subsystems may refer to the same hardware address.
