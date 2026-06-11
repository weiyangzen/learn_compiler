# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_stateless.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_stateless.c`
- Purpose: stateless-decoder-specific controls, request API integration, dynamic format table generation from firmware capabilities, and stateless decode worker.
- Important symbols: `mtk_stateless_controls[]` enumerates per-codec request controls; `mtk_vdec_s_ctrl()` inspects SPS/frame metadata to detect 10-bit streams and switch capture formats; media request ops allocate a `mtk_vcodec_dec_request` wrapper and use manual completion; `mtk_vcodec_get_supported_formats()` fills global `mtk_video_formats`/defaults from `dec_capability`.
- Dependencies/integration: plugs into common frontend via `mtk_vdec_8183_pdata`, `mtk_lat_sig_core_pdata`, and `mtk_vdec_single_core_pdata`; interacts with `vdec_if_decode()` in request-driven mode and with common code’s media-controller registration.
- Risks/study notes: supported-format tables are global static state initialized lazily, so cross-device/platform coexistence would need care; 10-bit capture uses forced `bytesperline = buf_w * 5 / 4`; request lifetime correctness depends on the extra `kref` held around decode completion.
