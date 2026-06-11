## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is part of an AMD DCN 3.2 register bitfield header. It contains preprocessor constants for register field shifts and masks, used by driver code to construct, update, and decode memory-mapped GPU display/audio registers. The visible content is data-only: no functions, structs, includes, or executable logic.

Important symbol families visible here:

- `MMHUBBUB_*`: warmup control/status, base addresses, VMID, memory power, clock gating, soft reset, client unit IDs, and DMU interface error fields.
- `AZALIA_*`, `AZF0STREAM*`, `AZF0ENDPOINT*`, `AZF0INPUTENDPOINT*`: HDMI/DP audio controller and codec register fields, including DMA behavior, DTO timing, CRC controls, stream index/data windows, endpoint register access, clock/power states, and connectivity overrides.
- `DCHUBBUB_ARB_*`: display hub arbitration, QoS forcing, DRAM self-refresh/P-state controls, USR retraining, watermark sets `A` through `D`, MALL status/control, timeout handling, and global timer setup.
- `DCHUBBUB_SDPIF_*`, `DCN_VM_*`: SDPIF request/response status, security levels, VM aperture/location, context page table base/start/end registers for VM contexts `0` through `15`, VM default address, and VM fault control/status/address fields.
- `HUBP0_*`, `HUBPREQ0_*`, `HUBPRET0_*`: plane 0 display hub pipe register fields for surface format, tiling, viewport, request sizing, blanking, clocking, MALL use, surface addresses, DCC/TMZ control, flips, timing/watermark delivery, cursor timing, memory power, status, and read-line interrupts.

Dependencies are implicit rather than expressed in this chunk. These macros are normally consumed by AMDGPU/DC display register helper code that pairs them with register address definitions and read-modify-write helpers. The naming convention uses `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which allows generic macros to pack field values as `(value << SHIFT) & MASK`.

Integration role: this header is an ABI-adjacent hardware contract between the driver and DCN 3.2 display hardware. Incorrect values here would affect low-level display behavior: memory fetch timing, watermark programming, VM fault handling, power gating, clock gating, audio DMA/control, surface flips, and interrupt/status decoding.

Risks and gotchas:

- This is a partial chunk. The first visible line appears to be missing `#define`, and the final visible macro is truncated after `HUBPRET0_HUBPRET_READ_LINE_STATUS__PIPE_READ_LINE0_OUTSIDE__SHIFT`; avoid treating this excerpt as syntactically complete.
- Many fields are write-one-clear/status/control style by name, such as `*_CLEAR`, `*_ACK`, `*_STATUS`, and interrupt fields. Driver users must distinguish status reads from clearing writes.
- Several masks cover high bits, e.g. `0x80000000L`, `0xF0000000L`, and wide address fragments. Signedness assumptions in C expressions should be handled carefully by existing register helpers.
- Repeated register groups such as VM contexts `0..15`, streams `0..15`, and endpoints `0..7` are mechanically patterned. Copy/paste or generated-header drift can create subtle per-instance mismatches.
- Address fields are split into low/high registers, often with only 4, 16, 20, 21, or 24 significant high bits. Consumers need the matching hardware address granularity from surrounding code/specs.

Study notes:

- Treat this as generated hardware metadata, not hand-authored algorithmic code.
- The most useful reading strategy is by address block comments: MMHUBBUB, Azalia audio, DCHUBBUB arbitration/VM, HUBP/HUBPREQ/HUBPRET plane 0.
- For driver behavior, search consumers of specific macro prefixes rather than this file alone, especially `DCHUBBUB_ARB_WATERMARK_CHANGE_CNTL`, `DCN_VM_FAULT_STATUS`, `HUBPREQ0_DCSURF_FLIP_CONTROL`, and `HUBP0_DCHUBP_CNTL`.
- Plane-specific prefixes here are `0` variants; corresponding files or later chunks may define additional planes.
