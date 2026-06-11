## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

This chunk is a generated register-field mask header for AMD DCN 2.1.0 display hardware. It defines preprocessor constants for bit `__SHIFT` and `__MASK` values, grouped by hardware block and pipe instance. There is no executable logic here; its purpose is to let driver code pack/unpack MMIO register fields correctly.

Important visible symbol groups:
- `DC_PERFMON7/8/9_*`: performance monitor counter/control/state fields. These cover event selection, counter enable/restart/interrupt bits, counted-value selection, start/stop gating, and high/low counter value readback.
- `HUBP1/2/3_*`: hub pipe display-surface programming fields such as pixel format, rotation/mirroring, tiling, viewport coordinates, request sizing, blank/disable state, clock gating, timeout/underflow status, and measurement-window/perfmon control.
- `HUBPREQ1/2/3_*`: request-generator fields for surface pitch, primary/secondary/meta surface addresses, DCC/TMZ surface control, flip control/interrupts, in-use tracking, TTU/QoS knobs, VM aperture/L1 TLB control, vblank/flip/nominal timing parameters, cursor request tuning, and memory power control/status.
- `HUBPRET1/2_*`: return-path / DET buffer / read-line control and interrupt fields.
- `CURSOR0_1` and `CURSOR0_2_*`: hardware cursor control, size/position/hotspot, stereo offsets, memory power, and DMDATA sideband transfer/QoS/status.

Dependencies and integration role:
- This header depends on matching register-address definitions elsewhere; these masks are only useful when paired with the corresponding register offsets and register read/write helpers.
- The repeated per-instance naming (`HUBP1`, `HUBP2`, `HUBP3`, similarly `HUBPREQ*`, `CURSOR0_*`, `DC_PERFMON*`) shows how the driver can use the same programming model across multiple display pipes while targeting distinct MMIO registers.
- Address-block comments act as the only structural metadata in this chunk and are useful for mapping macros back to hardware subunits.

Risks:
- This file is highly duplication-heavy; copy/regeneration mistakes would be hard to spot in review.
- Callers get no type safety: writing the wrong `*_MASK`/`*_SHIFT` pair to a similarly named register is easy.
- Many fields are hardware-critical: surface addresses, TZM/TMZ bits, DCC enablement, VM/TLB controls, QoS/TTU timing, and underflow/timeout flags can all cause subtle display failures if misprogrammed.
- The chunk begins mid-definition (`EL_MASK`), so this is not a complete view of the file.

Study notes:
- Treat this as ABI-adjacent hardware interface data, not business logic.
- The most important reading pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD__MASK`; driver code will usually shift values into these masks or extract values with them.
- The visible repetition suggests the source is machine-generated from hardware register specs; if behavior differs across pipes, the divergence would likely be in offsets or instance coverage rather than field layout.
