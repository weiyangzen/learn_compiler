# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_frame_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_frame_public.h`
Core frame ABI: plane descriptors, format-specific plane unions, frame info, crop info, frame delay enum, and `struct ia_css_frame` with `vb2_v4l2_buffer` first for videobuf2 embedding. Important integration points are `data`/`data_bytes`, `dynamic_queue_id`, `buf_type`, `exp_id`, and the allocation/free helpers. Risks are ABI and ownership complexity: this struct serves both V4L2 buffer integration and internal CSS use, and union interpretation depends strictly on `frame_info.format`.
