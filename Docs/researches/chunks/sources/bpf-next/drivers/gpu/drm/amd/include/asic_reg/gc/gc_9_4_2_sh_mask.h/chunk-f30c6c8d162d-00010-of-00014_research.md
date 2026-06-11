## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

Partial view of an AMD GC 9.4.2 register bitfield mask header. This chunk contains only preprocessor constants: each hardware register field is represented as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. There are no functions, types, includes, or executable logic visible.

Purpose: provide compile-time bit positions and masks for AMD GPU driver code that programs or decodes GC/MMIO registers. The visible chunk covers several address blocks: RLC control/status, RMI/RMIDEC, shader decoder state, compute dispatch state, and SPI/SX debug/status registers.

Important symbol families:
- `RLC_*`: run-list/controller style fields for SERDES access, GPM scratch/general registers, SPM/SRM memory control, UTCL1 status/error handling, semaphores, clock counters, EDC counters, DSM error-injection controls, and dynamic sleep controls.
- `RMI_*`: request/memory interface controls and status, including `RMI_GENERAL_CNTL`, `RMI_GENERAL_STATUS`, subblock FIFO counters, xbar/arbitration config, UTCL1 control, TCIW formatter controls, scoreboard flush/invalidation state, clock control, and spare registers.
- `SPI_SHADER_*`: shader program register resources for PS/VS/GS/HS/LS/ES, including program base low/high, resource registers, CU enable masks, wave limits, VGPR/SGPR counts, LDS sizing, exception enables, and 32 user-data registers per visible stage/common block.
- `COMPUTE_*`: compute dispatch setup, dimensions, starts/restarts, program address/resource registers, VMID, resource limits, static thread management per SE0-SE7, temporary ring size, relaunch/restore fields, dispatch IDs, checksum, and user data.
- `SX_DEBUG_1`, `SPI_*`: shader/export debug, start phase, DSM/EDC controls, PS CU enable, and wave lifetime limit/status registers.

Configuration pattern: all values are literal hexadecimal constants with `L` suffix. Most registers are 32-bit, with full-width data masks such as `0xFFFFFFFFL`; address high fields are often narrower, e.g. `*_HI__MEM_BASE_MASK 0xFFL` or `*_ADDR_HI__ADDR_MASK 0xFFFFL`. Reserved fields are explicitly represented, which matters for read/modify/write code that must preserve or avoid touching reserved bits.

Dependencies: the chunk itself has no visible dependencies. Its practical dependency is naming agreement with companion register offset headers and driver helper macros that likely combine `*_SHIFT` and `*_MASK` for MMIO packing/unpacking. Those companion files are not visible here, so exact callers cannot be identified from this prompt.

Integration role: this is hardware ABI metadata for the AMD DRM driver. Driver code can use these constants to construct register values for shader setup, compute dispatch, memory translation behavior, error reporting, power/clock gating, and diagnostic/error-injection paths without hardcoding numeric bit positions inline.

Risks:
- A wrong mask or shift silently programs incorrect hardware bits; many fields control VMID invalidation, UTCL1 behavior, dispatch resources, error injection, or clock/power state.
- Reserved masks are visible but do not by themselves enforce safe writes; callers must still preserve reserved bits where required.
- The chunk starts mid-definition and ends mid-`SPI_WF_LIFETIME_STATUS_0`, so file-level guards, generation provenance, complete register coverage, and trailing definitions are not visible.
- Similar repeated register families across stages and SEs make copy/paste or generated-data drift hard to review manually.

Study notes: read this as a generated register map, not hand-authored driver logic. The useful mental model is `value = (field << SHIFT) & MASK`, usually in code that writes MMIO registers or decodes status. Focus on clusters: RLC for controller/internal memory and error controls, RMI for request routing and VM invalidation/scoreboard behavior, SPI shader registers for graphics pipeline program state, and `COMPUTE_*` for compute dispatch ABI.
