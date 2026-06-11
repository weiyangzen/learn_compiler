# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-isp.c

Source group: `group-002272-7d3d09e22b14`
Grouped report: `Docs/researches/groups/group-002272-7d3d09e22b14_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-isp.c`
- Purpose: generic validator for V4L2 ISP parameters/statistics buffers, currently focused on buffer size, version, per-block type, flags, and layout consistency.
- Important symbols: `v4l2_isp_params_validate_buffer_size()` and `v4l2_isp_params_validate_buffer()`.
- Dependencies: `media/v4l2-isp.h` buffer/block layouts, `vb2_get_plane_payload()`, and device debug logging.
- Integration role: shared validation helper for drivers using the new generic ISP parameter format instead of open-coding header/block checks.
- Risks: validation is structural only; it does not validate semantic contents of block payloads. Only plane 0 is examined, and accepted versions are explicitly limited to V0/V1 for compatibility with early adopters.
- Study notes: disabling a block is special-cased to allow a header-only block (`sizeof(*block)`), while normal enabled blocks must exactly match the size supplied by the caller’s `type_info[]` table.
