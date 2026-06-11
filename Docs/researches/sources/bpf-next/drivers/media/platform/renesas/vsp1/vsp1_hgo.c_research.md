# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hgo.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hgo.c`
This implements the 1D histogram generator: subdevice/statistics-video creation via the shared histogram API, stream-time setup of crop/downscale/max-RGB/bin-count parameters, and frame-end readout of histogram data into queued metadata buffers. Important symbols are `vsp1_hgo_frame_end()`, `V4L2_CID_VSP1_HGO_MAX_RGB`, `V4L2_CID_VSP1_HGO_NUM_BINS`, and `hgo_configure_stream()`; the main study note is that gen>=3 adds 256-bin mode while older gens stay at 64 bins.
