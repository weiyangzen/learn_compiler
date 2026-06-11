## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated AMD DCN 3.5.1 register field mask/shift header. It contains only C preprocessor constants, pairing each hardware register field with `__SHIFT` and `_MASK` values for bitfield extraction and programming. The visible range covers display performance monitors, Azalia/HD-audio blocks, DCHUBBUB memory/VM/arbitration controls, HUBP/HUBPREQ/HUBPRET plane request/return paths, cursor registers, and repeated VM-context register definitions.

Important symbol families visible here:

- `DC_PERFMON4_*`, `DC_PERFMON5_*`, `DC_PERFMON6_*`: performance counter control, state, interrupt, count high/low, clock/run enable, counter select, stop/select, and counted-value fields.
- `AZALIA_*`, `AZF0ENDPOINT*`, `AZF0STREAM*`, `AZF0INPUTENDPOINT*`: audio codec endpoint/stream indirect register access, DMA snoop/isochronous controls, CRC blocks, DTO timing, power-state, channel count, and port connectivity overrides.
- `DCHUBBUB_*`: display hub memory client controls, SDPIF status/credit handling, VM framebuffer/AGP/HBM ranges, CRC/stat counters, compbuf/DET sizing, memory power controls, arbitration watermarks A-D, host VM QoS, timeout detection, global timer, soft reset, clocks, and debug access.
- `DCN_VM_CONTEXT0_*` through `DCN_VM_CONTEXT15_*`: per-VM page-table depth/block-size plus base/start/end address high/low fields.
- `HUBP0_*`, `HUBP1_*`, `HUBPREQ0_*`, `HUBPRET0_*`: plane surface format/tiling/viewport, request sizing, surface address/meta address, flip control/interrupts, TTU/QoS timing, VM aperture/TLB, blank/prefetch/nominal/flip/vblank timing, memory power state, return-path read-line/vblank interrupts.
- `CURSOR0_0_*`: cursor enable/mode/address/size/position/hotspot/stereo, cursor memory power, and DMDATA controls/status/QoS.

Dependencies are implicit: consumers need matching register-address definitions, likely from adjacent `*_offset.h`/`*_dcn_3_5_1*.h` headers, plus AMD display register helper macros that combine register names with these `_MASK` and `__SHIFT` constants. This file itself defines no functions, types, includes, or build logic in the visible chunk.

Integration role is ABI/hardware-facing rather than algorithmic. These constants encode the hardware contract for bit positions in memory-mapped registers. Driver code can use them to compose register writes and decode register reads without hardcoding numeric bit positions at call sites.

Risks:

- Values must exactly match the ASIC register specification; a single wrong mask or shift can silently program unrelated hardware bits.
- Many fields are write-clear/status/ack style, such as interrupt clear/status bits and fault/status clear bits, so misuse by callers can lose diagnostics or acknowledge events prematurely.
- Repeated numbered blocks are easy to mix up manually: `PERFMON4/5/6`, `DCN_VM_CONTEXT0..15`, endpoint/stream indices, and `HUBP0/HUBP1` variants.
- Several address fields split high/low halves and include VMID/TMZ/control bits in the high register; callers must mask and shift carefully to avoid truncation or setting control bits as address bits.
- The chunk begins and ends mid-file, so include guards, provenance comments, and complete symbol coverage are not visible here.

Study notes: read this as data, not control flow. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; masks show field width and register placement, while shifts show how to pack/unpack values. For compiler or tooling study, this is representative of generated hardware headers: very large macro surfaces, no type safety, and strong reliance on naming consistency across register address headers and helper macros.
