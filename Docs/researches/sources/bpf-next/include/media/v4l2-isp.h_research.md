# Research: sources/bpf-next/include/media/v4l2-isp.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-isp.h`
- Purpose/integration: helper API for the newer generic ISP parameter-buffer ABI. It validates extensible parameter buffers submitted through vb2 before drivers consume configuration blocks.
- Key symbols/deps: `v4l2_isp_params_buffer_size()` computes full struct size for variable payloads; `v4l2_isp_params_validate_buffer_size()` checks vb2/user buffer sizing first, then `v4l2_isp_params_validate_buffer()` validates each block using driver-supplied `v4l2_isp_params_block_type_info[size]`. Depends on UAPI `linux/media/v4l2-isp.h`, plus `struct device` and `struct vb2_buffer`.
- Risks/study notes: the comments explicitly require copying user-submitted data into kernel-owned memory before final validation/use to prevent post-submit mutation. This header is new and ABI-facing, so block-type tables and size checks are the primary trust boundary.
