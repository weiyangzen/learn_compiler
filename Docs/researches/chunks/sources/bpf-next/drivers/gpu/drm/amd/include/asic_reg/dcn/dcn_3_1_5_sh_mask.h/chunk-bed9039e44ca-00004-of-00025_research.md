## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register shift/mask header. It defines preprocessor constants for bitfield positions (`__SHIFT`) and masks (`_MASK`) used when programming display hardware registers in the AMD DRM driver. The visible portion covers DCN VM contexts, VM fault reporting, display performance monitors, HUBP/HUBPREQ/HUBPRET blocks, cursor blocks, and repeated per-pipe register layouts for HUBP instances 0, 1, and part of 2.

Important symbol groups include:

- `DCN_VM_CONTEXT8_*` through `DCN_VM_CONTEXT15_*`: page table control, base, start, and end address bitfields for VM contexts. Control fields expose page table depth and block size; address fields are mostly full-width low 32-bit values plus 4-bit high logical page number fields.
- `DCN_VM_DEFAULT_ADDR_*`, `DCN_VM_FAULT_CNTL`, `DCN_VM_FAULT_STATUS`, `DCN_VM_FAULT_ADDR_*`: default VM address configuration and fault interrupt/status decoding, including VMID, table level, pipe, interrupt status, and fault address.
- `DC_PERFMON6_*`, `DC_PERFMON7_*`, `DC_PERFMON8_*`: display performance counter control/status definitions. These configure event selection, counted value selection, increment mode, hardware start/stop, interrupt enable/status/ack, counter read selectors, and high/low counter value fields.
- `HUBP0_*`, `HUBP1_*`, `HUBP2_*`: hub pipe display surface configuration fields, including pixel format, rotation, mirroring, tiling mode, viewport dimensions, request sizing, soft reset/blanking, clock gating/status, timeout/underflow status, and measurement window controls.
- `HUBPREQ0_*`, `HUBPREQ1_*`, partial `HUBPREQ2_*`: surface pitch, VMID, primary/secondary luma/chroma surface addresses, metadata addresses, DCC/TMZ controls, flip control/interrupts, in-use surface tracking, TTU/QoS timing, VM aperture/TLB controls, prefetch/vblank/flip/nominal delivery parameters, cursor delivery settings, and memory power control/status.
- `HUBPRET0_*`, `HUBPRET1_*`: return/read-line control, vblank/read-line interrupt fields, memory power state, crossbar source selection, and DET buffer base address fields.
- `CURSOR0_0_*`, `CURSOR0_1_*`: cursor enable/mode/pitch/TMZ, cursor address, size, position, hotspot, stereo offsets, memory power state, and DMDATA control/status/QoS fields.

Dependencies are implicit: this header provides constants consumed by AMD DC display code and register access macros elsewhere. It does not define functions, types, or storage. Correct use depends on companion address headers and register programming helpers that combine register offsets with these field masks/shifts.

Its integration role is ABI/binary-tooling-relevant at the hardware interface level: these constants encode the bit layout expected by DCN 3.1.5 display hardware. Driver code likely uses them to construct MMIO register values and decode hardware status. The repeated instance numbering (`HUBP0`, `HUBP1`, `HUBP2`, `DC_PERFMON6`-`8`, cursor instance suffixes) supports per-pipe programming through similarly shaped register blocks.

Risks and cautions:

- This chunk begins and ends mid-file, so surrounding include guards, license text, earlier/later registers, and complete `HUBPREQ2` definitions are not visible.
- These values must match the hardware specification exactly; incorrect masks or shifts can corrupt display address programming, VM handling, flip timing, cursor state, power gating, or interrupt handling.
- Many fields are status/clear/ack bits. Callers must know whether a bit is write-one-to-clear, read-only, or latched; that semantic is not encoded here.
- Address fields split low 32 bits and high 16 bits or 4 bits depending on register. Code using these macros must preserve the expected address granularity and high-bit truncation.
- The repetitive generated naming makes copy/paste mistakes easy to miss, especially across `HUBP0/1/2` and `HUBPREQ0/1/2`.

Study notes: read this file as a hardware register map rather than logic. The main pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; driver code will shift values into position and mask/update registers. Focus on the block prefixes to understand display pipeline responsibilities: `DCN_VM` for display VM, `HUBP` for hub pipe fetch/control, `HUBPREQ` for request/address/timing setup, `HUBPRET` for return/read-line signaling, `CURSOR` for cursor plane programming, and `DC_PERFMON` for performance counters.
