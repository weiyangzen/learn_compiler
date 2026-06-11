# Research: sources/bpf-next/drivers/staging/media/meson/vdec/codec_vp9.c

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_vp9.c`
- Purpose: large VP9 backend running on the HEVC block. It manages workspace layout, parser/RPM state, loop-filter probability adaptation, reference-frame bookkeeping, SAO/MMU/FBC programming, and decoded-frame output/drain.
- Important symbols/config: extensive register aliases onto HEVC scratch space; huge fixed workspace layout (`*_OFFSET`, `SIZE_WORKSPACE`); `union rpm_param` mirrors firmware-parsed VP9 headers; `struct codec_vp9` tracks refs, loop-filter state, FBC/MMU buffers, and current/previous frames; `adapt_coef_probs()` is the software-side VP9 probability adaptation engine.
- Dependencies/integration: reuses `codec_hevc_common` for FBC/MMU buffer management and decode-head setup; uses `amvdec_src_change()`, `amvdec_dst_buf_done()`, `v4l2_m2m` dst queue removal, and HEVC register helpers.
- Risks: `codec_vp9_stop()` frees workspace and FBC buffers but not MMU headers/maps, so MMU mode leaks memory unless another path frees them. `codec_vp9_save_refs()` is explicitly `FIXME` and only logs on resized-stream reference preservation. `codec_vp9_show_existing_frame()` currently only logs, so that VP9 bitstream feature is not actually surfaced here. The reference/list bookkeeping is complex and easy to desynchronize.
- Study notes: this is the most firmware-protocol-heavy file in the subset. The key flow is `threaded_isr -> adapt probs/update refs -> fetch RPM -> maybe source change -> process frame -> program MC/SAO/deblock -> kick decode`.
