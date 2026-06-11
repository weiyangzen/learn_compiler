## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Partial view of a generated AMD GC 9.0 register bitfield mask header. This chunk contains only preprocessor definitions: each hardware register field is represented by paired `__SHIFT` and `_MASK` macros for composing, extracting, or testing 32-bit register values.

Important symbol groups visible:

- Shader program/user-data registers for graphics stages: `SPI_SHADER_USER_DATA_VS_0..31`, `SPI_SHADER_PGM_RSRC*_GS`, `SPI_SHADER_USER_DATA_ES_0..31`, `SPI_SHADER_PGM_RSRC*_HS`, `SPI_SHADER_USER_DATA_LS_0..31`, and `SPI_SHADER_USER_DATA_COMMON_0..31`.
- Compute dispatch/programming registers: `COMPUTE_DISPATCH_INITIATOR`, dimensions/start/restart registers, thread counts, program address registers, `COMPUTE_PGM_RSRC1/2`, `COMPUTE_RESOURCE_LIMITS`, static CU/thread management, VMID, trap/restore/relaunch, and `COMPUTE_USER_DATA_0..15`.
- Command processor blocks under visible comments `addressBlock: gc_cppdec` and `gc_cppdec2`: `CP_DFY_*`, ring buffer base/control/read/write pointer registers, doorbell controls/ranges, VMID/preempt/status, interrupt control/status for rings and ME/MEC pipes, UTCL1 control/status/error registers, ECC/error/debug registers, microcode program-counter/interrupt-routine start registers, and scheduler doorbell controls.
- Many data/address fields are full-width pass-throughs with `__SHIFT 0x0` and `_MASK 0xFFFFFFFFL`; high address halves are often limited to `0xFFL` or `0x0000FFFFL`.

Dependencies are implicit C preprocessor usage only. This header does not define functions, types, includes, or storage. It is intended to be included by AMDGPU driver code that writes MMIO/packet/register values using these masks and shifts, likely alongside companion address headers that define register offsets.

Integration role: this file is ABI/binary-tooling relevant because the numeric bit positions encode the hardware programming interface for GC 9.0 GPUs. Callers depend on these constants to configure shader resources, compute dispatch state, command processor queues, doorbells, interrupts, error handling, VMID/preemption, cache/UTCL1 behavior, and ring buffers.

Risks and gotchas:

- A wrong mask or shift silently programs the wrong hardware bit; review changes against authoritative register specs or generated source data.
- Several similarly named registers differ subtly, e.g. `CP_INT_STATUS_RING0` uses `GCNTX_BUSY_INT_STAT` while nearby ring status macros use `CNTX_BUSY_INT_STAT`.
- Repeated families such as `CP_ME1_PIPE*_INT_*` and `CP_ME2_PIPE*_INT_*` invite copy/paste mistakes.
- Address fields with nonzero shifts, such as doorbell offsets and ring pointer addresses shifted by `0x2`, imply alignment requirements.
- This chunk starts mid-definition and ends truncated at `#define CP_SD`, so surrounding guard/include context and later field definitions are unavailable here.

Study notes: read macro names as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. To encode a field, shift the value by `__SHIFT` and mask with `_MASK`; to decode, mask then shift down. Group comments mark hardware register blocks and are useful anchors when tracing where driver code configures graphics, compute, and command-processor state.
