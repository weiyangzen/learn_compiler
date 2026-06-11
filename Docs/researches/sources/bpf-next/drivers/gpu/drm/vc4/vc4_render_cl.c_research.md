# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_render_cl.c

Source group: `group-001821-8103c694ff4e`
Grouped report: `Docs/researches/groups/group-001821-8103c694ff4e_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_render_cl.c`
- Purpose: kernel-side render command list generator for tile load/store, optional bin-sublist dispatch, and EOF sequencing, replacing user-supplied RCL validation with a constrained builder.
- Important symbols/deps: `struct vc4_rcl_setup`, raw writers `rcl_u8/u16/u32`, `emit_tile()`, `vc4_create_rcl_bo()`, surface setup helpers, and `vc4_get_rcl()`; depends on `vc4_packet.h` packet opcodes/sizes and validator utilities like `vc4_use_bo()` and `vc4_check_tex_size()`.
- Risks/study notes: the precomputed `size`/`loop_body_size` accounting must stay exactly aligned with `emit_tile()` and clear/setup paths because BO writes are unchecked pointer bumps until the final `BUG_ON`; full-res/MSAA handling is subtle and directly affects which BOs are treated as render targets.
