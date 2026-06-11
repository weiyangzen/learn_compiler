# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-v4l2.c

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-v4l2.c`
- Purpose: live-display capture node for the currently selected display channel or multi-view composition.
- Important symbols/config:
  - Fixed capture format is `V4L2_PIX_FMT_UYVY`; geometry is based on `video_hsize` and doubled field count.
  - `solo_win_setup()` and helpers `solo_v4l2_ch_ext_4up()` / `_16up()` program display windows for single-channel, 4-up, or 16-up modes.
  - `erase_on()` / `erase_off()` blank frames during source switching to avoid torn content.
  - `solo_fillbuf()` copies a frame from display SDRAM via `solo_p2m_dma_t()` or synthesizes a blank image while erase is active.
  - Capture servicing is done by a display thread woken by `SOLO_IRQ_VIDEO_IN`.
- Dependencies/integration:
  - Uses vb2 DMA-contig, Techwell video-status reporting for `ENUM_INPUT`, and `solo_set_video_type()` for PAL/NTSC switching.
  - `solo_set_video_type()` reinitializes display, encoder, and Techwell chips, then updates all encoder mode headers.
- Risks:
  - Input switching spins in `while (erase_off(...))` loops.
  - Only one output format is supported; `s_fmt` rejects anything that diverges from current hardware layout.
  - Capture is of the display page, not a direct raw-input path.
- Study notes:
  - `old_write` tracks the hardware display page index; buffer delivery is page-change driven, not timer driven.
  - Extended inputs are synthetic multi-view layouts appended after physical camera inputs.
