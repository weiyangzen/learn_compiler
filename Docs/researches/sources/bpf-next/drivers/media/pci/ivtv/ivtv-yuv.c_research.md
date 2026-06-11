# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-yuv.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-yuv.c`
- Purpose: YUV playback support, including user-DMA frame upload, frame queueing, scaling/window calculations, filter programming, vsync-driven buffer rotation, and cleanup.
- Important symbols: `yuv_offset[]`; DMA prep `ivtv_yuv_prep_user_dma`; filter helpers `ivtv_yuv_filter_check`, `ivtv_yuv_filter`; geometry handlers `ivtv_yuv_handle_horizontal`, `ivtv_yuv_handle_vertical`, `ivtv_yuv_window_setup`; runtime helpers `ivtv_yuv_setup_frame`, `ivtv_yuv_setup_stream_frame`, `ivtv_yuv_udma_stream_frame`, `ivtv_yuv_prep_frame`, `ivtv_yuv_frame_complete`, `ivtv_yuv_close`.
- Dependencies: UDMA subsystem, decoder MMIO registers, vsync IRQ/workflow, OSD geometry from framebuffer code, and `yuv_playback_info` state.
- Integration role: implements the non-MPEG decode path and direct frame presentation logic for the PVR350-style YUV output engine.
- Risks: extensive hardware register programming with many empirically derived constants and comments describing “fudges”; frame setup depends on interlace heuristics, OSD tracking, and ring-buffer coordination with the IRQ handler.
- Study notes: this is the most hardware-tuned file in the subset. Read together with `ivtv_irq_vsync`, `IVTV_IOC_DMA_FRAME`, and `ivtvfb` OSD geometry handling.
