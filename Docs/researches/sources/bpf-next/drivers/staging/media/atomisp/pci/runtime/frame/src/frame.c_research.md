# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/frame/src/frame.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/frame/src/frame.c`
- Core frame implementation: allocation/free, per-format plane layout calculation, padded-width rules, frame comparison, DMA-port derivation, and host→SP frame-info conversion.
- Important logic lives in `ia_css_frame_init_planes` and helpers such as `frame_init_nv_planes`, `frame_init_yuv_planes`, `frame_init_qplane6_planes`, `ia_css_frame_pad_width`, and `ia_css_elems_bytes_from_info`. Allocation uses `hmm_alloc` for frame data and `kvmalloc/kvfree` for the descriptor.
- Risks/study notes: per-format sizing is highly hardware-specific and easy to regress, especially around `RAW_PACKED`, `NV12_TILEY`, even-height rounding, and `NV12_16`’s special DMA semantics. Some APIs do weak/null validation (`ia_css_frame_is_same_type` dereferences frame pointers before checking), so callers are expected to uphold invariants.
