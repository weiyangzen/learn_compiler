# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_composer.c

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_composer.c`
- Purpose: software compositor for VKMS. It blends active planes line-by-line, applies plane color pipelines and CRTC gamma LUT, computes CRCs, and optionally writes back composed output.
- Important symbols: `lerp_u16()`, `get_lut_index()`, `apply_lut_to_channel_value()`, and `apply_3x4_matrix()` are KUnit-visible math primitives; `blend_line()` handles src/dst rect mapping plus rotation; `compose_active_planes()` allocates scanline buffers; `vkms_composer_worker()` performs frame composition and CRC/writeback completion.
- Dependencies: DRM atomic helpers, blending/colorop APIs, CRC32, fixed-point math, writeback helpers, LUT definitions from `vkms_luts.h`, and `vkms_plane_state` callbacks supplied by format code.
- Integration role: this is the core renderer behind VKMS CRC capture and writeback. `vkms_crtc.c` schedules `composer_work`, and plane/readback format handlers plug in through function pointers.
- Risks: correctness depends on several invariants checked only with `WARN_ON`; color pipelines may intentionally produce temporarily out-of-range signed values before final clamp; line-buffer allocation failure drops composition for the frame.
- Study notes: the key execution order is background fill -> per-plane read/transform/blend -> CRTC gamma LUT -> CRC/writeback. Rotation handling is done by inverse-transforming destination scanlines back into source coordinates.
