# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpu.h

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpu.h`
- Small public driver header for V4L2-facing Wave5 types and helpers.
- Key symbols: `struct vpu_src_buffer`, `struct vpu_dst_buffer`, `enum vpu_fmt_type`, `struct vpu_format`, inline converters `file_to_vpu_inst()` / `wave5_ctrl_to_vpu_inst()`, `wave5_vpu_both_queues_are_streaming()`.
- Dependencies: V4L2 control/ioctl/event/fh/vb2 headers plus Wave5 config/API headers.
- Integration role: gives encoder/decoder front-ends shared container conversions and format metadata abstractions without exposing backend register details.
- Visible risks: source/destination private buffer wrappers are defined here but are not used in the shown encoder file; that can complicate reasoning about actual buffer ownership if other files mix raw `vb2_v4l2_buffer` and wrapped buffers.
- Study notes: this header is the thin bridge between generic V4L2 plumbing and the larger `vpu_instance`/`vpu_device` model defined in `wave5-vpuapi.h`.
