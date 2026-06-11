## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCN 3.0.0 display hardware. It contains only `#define` constants for bit `__SHIFT` and `__MASK` values, so its purpose is to let low-level driver code pack/unpack MMIO register fields without hardcoding literals in executable logic.

Important visible symbol families:
- `DC_PERFMON6/7/8_*`: performance monitor counter/control/state registers. Visible fields cover event selection, count mode, start/stop gating, interrupt enable/ack/status, counter state selection, and high/low counter value reads.
- `HUBP1/2/3_*`: per-pipe hubp surface and fetch configuration. Visible fields include surface pixel format, rotation/mirroring, tiling, viewport geometry, request sizing, blanking/disable/underflow status, clock gating, VM page size, and perf measurement windows.
- `HUBPREQ1/2/3_*`: hubp request scheduling and memory request timing. Visible fields cover surface pitches and addresses, DCC/TMZ surface control, flip control/interrupts, in-use tracking, TTU/QoS knobs, VM/TLB control, vblank/flip/nominal timing parameters, cursor delivery, and SRAM power control.
- `HUBPRET1/2_*`: hubp return-path/read-line control and interrupts, including DET buffer base selection, crossbar source selection, read-line windows, and memory power state.
- `CURSOR0_1` / `CURSOR0_2_*`: cursor plane control, addresses, size/position/hotspot, stereo offsets, power state, and associated `DMDATA` transport/QoS/status registers.

Dependencies and integration role:
- No code, includes, or enums are visible here; this header is purely data for preprocessor consumers.
- These macros depend on companion register address definitions elsewhere in the ASIC register headers; on their own they do not identify register offsets.
- They are binary-tooling critical because they encode the exact hardware bit layout. Any caller building register values for DCN HUBP/HUBPREQ/HUBPRET/CURSOR/PERFMON blocks will rely on these constants matching silicon.

Patterns worth studying:
- Every field is emitted as paired `__SHIFT` and `__MASK` macros, which suggests automated generation from a hardware register database.
- The same block layout is replicated across instances (`1`, `2`, `3`), indicating per-pipeline register banks with mostly identical programming models.
- High/low address registers and per-plane `*_C` variants show how luma/chroma or primary/secondary surfaces are split in the hardware model.

Risks visible in this chunk:
- Heavy duplication creates copy/paste or generator drift risk across pipe instances; a single wrong literal would silently misprogram hardware.
- These values are hardware ABI, so “cleanup” edits are dangerous even if they look redundant.
- There is at least one suspicious spelling artifact, `SURFACE_INUSE_RAED_NO_LATCH`, which looks like a generated typo in the published symbol name; downstream code may already depend on that exact macro spelling.
- Because this is only a partial chunk, validation of completeness or consistency against register address tables is not possible from the prompt alone.
