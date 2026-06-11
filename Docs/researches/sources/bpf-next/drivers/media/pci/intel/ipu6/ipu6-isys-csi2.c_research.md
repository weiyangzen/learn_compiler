# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-csi2.c

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-csi2.c`
- Purpose: V4L2 subdevice implementation for an IPU6 ISYS CSI-2 receiver port, including format/crop handling, stream enable/disable, error logging, and SOF/EOF event generation.
- Important symbols: `csi2_supported_codes[]` enumerates accepted mbus formats; `ipu6_isys_csi2_calc_timing()` computes receiver delays from link frequency; `ipu6_isys_csi2_set_stream()` programs port FE/PPI/IRQ state and delegates PHY power; `ipu6_isys_csi2_enable_streams()`/`disable_streams()` connect media-stream routing to hardware start/stop; selection ops support vertical crop only.
- Dependencies: V4L2 subdev/media APIs, ISYS subdev helpers, remote sensor `get_link_freq`/`get_frame_desc`, and platform CSI register macros.
- Integration role: per-port front-end between remote sensors and the rest of the ISYS pipeline; it owns port IRQ/error handling and forwards frame-sync events to the subdev devnode.
- Risks: stream enable assumes a valid remote pad/subdev and accurate `nlanes`; crop code adjusts Bayer order based on offsets and silently constrains non-Bayer crops to even lines; error accumulation uses `receiver_errors` and must be drained correctly.
- Study notes: compare timing math and event flow here against the older IPU3 CIO2 driver; `ipu6_isys_csi2_get_remote_desc()` is the visible bridge from media-frame descriptors to internal VC routing.
