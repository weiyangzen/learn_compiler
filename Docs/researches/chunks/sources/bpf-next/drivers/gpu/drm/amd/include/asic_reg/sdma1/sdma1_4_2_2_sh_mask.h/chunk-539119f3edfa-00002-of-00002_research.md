## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h`

Partial view of an AMD GPU SDMA1 v4.2.2 register bitfield header. This chunk defines preprocessor `#define` constants for register field shifts and masks, mostly for SDMA1 RLC rings 6 and 7, with the tail of RLC5 `MIDCMD_CNTL` and the file-closing `#endif`.

Important symbols are grouped by hardware register comment names such as `SDMA1_RLC6_RB_CNTL`, `SDMA1_RLC6_IB_CNTL`, `SDMA1_RLC6_CONTEXT_STATUS`, `SDMA1_RLC6_DOORBELL`, and their `RLC7` equivalents. Each field has a `__SHIFT` and usually a corresponding `_MASK`, e.g. `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `CMD_VMID`, `SELECTED`, `IDLE`, `EXCEPTION`, `PREEMPTED`, `AQL_ENABLE`, and `MIDCMD_DATA0` through `MIDCMD_DATA8`.

The visible content has no functions, structs, includes, or executable logic. Its dependency surface is the C preprocessor: driver code can include this header and combine these masks/shifts with register read/write helpers. The values encode ABI-like hardware interface details, including ring buffer base/pointer layout, indirect buffer addressing, doorbell state, context-switch/preemption status, watermark limits, AQL controls, and mid-command save/restore data registers.

Integration role: this file provides named bitfield constants for AMDGPU SDMA1 register programming. The near-identical RLC6 and RLC7 blocks indicate repeated per-RLC queue/register layouts, enabling driver code to configure or inspect each queue using stable symbolic names instead of hard-coded bit positions.

Risks: these constants must exactly match the hardware specification; an incorrect mask or shift can corrupt register programming. Address fields have alignment encoded in masks/shifts, such as low address masks ending in `...FFFC` or `...FFE0`, so callers must preserve required alignment. Some fields are multi-bit status/configuration fields, not booleans, despite sharing the same naming style. Because this is a partial chunk, surrounding include guards, generated-file comments, register offset definitions, and consumers are not visible.

Study notes: read each register group as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. RLC6 and RLC7 are structurally parallel, so comparing their constants is useful for spotting generated-register consistency. The `MIDCMD_*` registers expose raw 32-bit data slots plus a control word with `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`, suggesting command state capture around preemption or split execution.
