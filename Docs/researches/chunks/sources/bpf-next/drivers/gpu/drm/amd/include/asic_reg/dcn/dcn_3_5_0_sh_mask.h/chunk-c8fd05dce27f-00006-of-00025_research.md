## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible region is data-only: no functions, structs, includes, or executable logic.

Important symbol groups visible:

- `DC_PERFMON4`, `DC_PERFMON5`, `DC_PERFMON6`: display controller performance monitor counters, state, control, interrupt status/ack, low/high counter value masks.
- `AZALIA_*`, `AZF0ENDPOINT*`, `AZF0STREAM*`, `AZF0INPUTENDPOINT*`: HD audio/Azalia codec endpoint, stream, DMA, CRC, power, connectivity, and codec parameter fields.
- `DCHUBBUB_*`: display hub buffer controls for SDPIF, VM aperture, memory power, CRC, DCC stats, compbuf/DET sizing, QoS/arbitration, watermarks, timers, timeout detection, debug, clocking, and soft reset.
- `DCN_VM_*`: display VM context page-table configuration for contexts `0` through `15`, default address, fault control/status/address fields.
- `HUBP0_*`, `HUBPREQ0_*`, `HUBPRET0_*`, `CURSOR0_0_*`: HUBP plane request/return path configuration, surface addresses, tiling, viewport, flip, VM/TLB, prefetch/timing parameters, memory power, interrupts, cursor, and DMDATA fields.
- The chunk begins mid-definition and ends while entering `HUBP1_DCSURF_TILING_CONFIG`, so this is not a complete file view.

Dependencies and integration role: these macros are meant to be consumed by AMDGPU DC display code that performs register read/modify/write operations. The file likely pairs with corresponding register offset/address headers and helper macros that combine `*_SHIFT` and `*_MASK` to encode or decode hardware register fields. The `L` suffix on masks makes these long integer constants, which matters for C integer typing in bit operations.

Risks:

- Any incorrect shift or mask directly corrupts hardware programming; there is no type safety or runtime validation here.
- Many fields are replicated across numbered hardware instances, so copy/paste or generation errors can affect only one pipe/context/perfmon and be hard to notice.
- Some names include awkward generated tokens such as `PERFCOUNTER_OFF_MASK_MASK` and `TIMEOUT_INT_MASK_MASK`; consumers must use the exact macro names.
- Multiword address fields are split into low/high masks, often with high fields limited to `0x0000FFFFL` or `0x0000000FL`; callers must preserve address width assumptions.
- Interrupt/status/clear fields share registers, so write paths need care to avoid accidentally acknowledging or clearing unrelated status bits.

Study notes: treat this file as an ASIC register ABI surface, not application logic. The useful way to read it is by subsystem prefix: perfmon, Azalia audio, DCHUBBUB, DCN VM, HUBP/HUBPREQ/HUBPRET, cursor. For each register, the mask width and shift define the legal encoded field width; values should be shifted then masked, or extracted by masking then shifting.
