## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield header. It defines `#define` constants for register field shifts and masks, used by low-level DRM/AMDGPU display code to pack, update, and read hardware register fields without hard-coded bit math.

Important visible symbol groups:

- `HUBPREQ0_*`, `HUBPREQ1_*`, `HUBPREQ2_*`: request-side HUBP/display plane fields for surface pitch, VMID, primary/secondary surface addresses, flip control, surface in-use tracking, expansion mode, TTU/QoS timing, VM aperture/TLB control, blank/prefetch/flip/nominal delivery timing, cursor request settings, UCLK p-state forcing, memory power control/status, and HUBPREQ status registers.
- `HUBP1_*`, `HUBP2_*`, `HUBP3_*`: HUBP plane configuration fields for pixel format, rotation/mirroring, tiling/address config, viewport coordinates/dimensions, request sizing, HUBP control/reset/underflow, clock gating/status, VMPG, MALL/sub-viewport cache behavior, MCACHE IDs, measurement windows, and MALL status.
- `HUBPRET0_*`, `HUBPRET1_*`, `HUBPRET2_*`: return/read-line side fields for DET buffer base, component crossbar selection, memory power controls, read-line window setup, vblank/read-line interrupts, read-line value/status.
- `CURSOR0_0_*`, `CURSOR0_1_*`, `CURSOR0_2_*`: cursor register fields for enable/mode/pitch, address high/low, size, position, hot spot, stereo offsets, destination offset, cursor memory power, DMDATA transport/QoS/status/SW data, and HUBP 3D LUT address/control/timing.

Dependencies are implicit C preprocessor use only: the file exposes constants, not functions or types. Downstream code likely combines these masks/shifts with register access helpers, but no such helpers are visible in this chunk. Naming convention encodes block instance and register/field: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Correctness of each numeric mask and shift directly controls MMIO register programming for display planes, cursors, VM/TLB behavior, timing, memory power, interrupts, and status decoding. The repeated `HUBP/HUBPREQ/HUBPRET/CURSOR` instance suffixes show the same register layout replicated across display pipe instances.

Risks and gotchas:

- The chunk starts mid-definition and ends mid-line, so the full header context, guards, includes, and complete `HUBP3_DCHUBP_CNTL` masks are not visible.
- Manual edits are high risk: a single wrong mask or shift can corrupt unrelated register fields.
- Many masks overlap intentionally within one register only by field layout; consumers must use the matching register instance prefix.
- Status/clear fields such as `*_STATUS_CLEAR`, `*_UNDERFLOW_CLEAR`, and interrupt clear masks may have write-one-to-clear semantics, but semantics are not defined in this header.
- Address fields split low/high halves, with high masks commonly `0x0000FFFFL`; callers must assemble addresses according to the hardware contract outside this file.

Study notes: read this as a register map slice, not application logic. Focus on repeated patterns across instances: `HUBPREQ1` and `HUBPREQ2` largely mirror each other; `CURSOR0_n` mirrors cursor fields per pipe; `HUBPRETn` mirrors read-line/interrupt handling. The most operationally important visible areas are surface address/flip control, QoS/TTU timing, VM/TLB fields, underflow/status bits, memory power controls, and cursor/DMDATA handling.
