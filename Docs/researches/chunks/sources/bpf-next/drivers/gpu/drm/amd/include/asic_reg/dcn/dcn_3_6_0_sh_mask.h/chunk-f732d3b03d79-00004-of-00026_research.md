## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a partial view of a generated AMD DCN 3.6.0 register shift/mask header. It defines `#define` constants for register bitfield positions (`__SHIFT`) and bit masks (`_MASK`) used by AMDGPU display code when programming DCN display hardware registers.

Purpose: provide symbolic names for packed hardware register fields, avoiding hard-coded bit constants in implementation code. The visible region covers DC hub/hubbub, VM, performance monitor, HUBP/HUBPREQ/HUBPRET, cursor, DMDATA, MALL, TTU/QoS, memory power, surface address/configuration, flip, viewport, and fault/status registers.

Important symbols and configuration:
- `DCHUBBUB_SDPIF_*`: SDPIF credit/status/error handling, host VM security level, force IO status, pipe security levels, noalloc, request rate limiting, and SDPIF memory power control.
- `DCN_VM_*`: framebuffer/AGP/HBM address windows, VM contexts `0` through `15`, page table base/start/end fields, default address, VM fault control/status/address fields.
- `DCHUBBUB_CRC_*`, `DCHUBBUB_DCC_STAT*`: CRC capture and DCC statistics fields.
- `DCHUBBUB_COMPBUF_*`, `DCHUBBUB_DET*_CTRL`, `DCHUBBUB_MEM_PWR_*`: compbuf/DET sizing and memory power state controls.
- `DC_PERFMON6_*` and `DC_PERFMON7_*`: performance counter control, state, interrupt, and value registers.
- `HUBP0_*` / `HUBP1_*`: per-pipe surface format, tiling, viewport, request sizing, blank/reset/underflow control, clocks, MALL status, and measurement window fields.
- `HUBPREQ0_*` / `HUBPREQ1_*`: surface pitch/address/meta-address registers, VMID settings, TMZ/DCC controls, flip controls/interrupts, TTU/QoS timing, aperture/TLB controls, prefetch/blank/nominal/flip timing parameters, memory power, and status registers.
- `HUBPRET0_*`: return path control, memory power, read-line interrupt/status/value fields.
- `CURSOR0_0_*`: cursor enable/mode/pitch/position/size/hotspot/stereo, cursor memory power, DMDATA address/control/QoS/status/software data.

Dependencies: this header has no visible functions or includes in the chunk. Its consumers are expected to combine these constants with register offsets from related ASIC register headers and with register read/write helpers/macros elsewhere in the AMDGPU DC display stack.

Integration role: it is ABI/binary-tooling-relevant because these constants encode hardware register layout. Driver code can use `MASK` and `SHIFT` pairs to build register values, extract status bits, acknowledge interrupts, clear sticky errors, and configure display memory, VM, cursor, and timing behavior for DCN 3.6.0 hardware.

Risks:
- Any incorrect mask/shift silently writes or reads the wrong hardware bits.
- Many status/clear fields sit in the same register; write-modify-write code must avoid accidentally clearing sticky status or enabling interrupts.
- Repeated register families for `HUBP0` and `HUBP1`, `HUBPREQ0` and `HUBPREQ1`, and VM contexts `0..15` are easy to update inconsistently.
- Several masks use high bits such as `0x80000000L`; consumers must use unsigned-width-safe operations where needed.
- This is a partial chunk, so surrounding include guards, generated-file metadata, register offsets, and later `HUBPREQ1` definitions are not visible here.

Study notes: read the names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For programming, values are typically shifted by `__SHIFT` and constrained by `_MASK`. For debugging, the register groups map cleanly to display memory fetch flow: HUBP configures plane fetch, HUBPREQ issues memory/VM requests, HUBPRET returns data/read-line status, DCHUBBUB coordinates shared buffering/VM/perf/fault behavior, and cursor/DMDATA blocks handle cursor and metadata paths.
