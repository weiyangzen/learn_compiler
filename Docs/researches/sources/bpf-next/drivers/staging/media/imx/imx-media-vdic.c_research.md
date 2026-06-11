# Research: sources/bpf-next/drivers/staging/media/imx/imx-media-vdic.c

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-media-vdic.c`
- Purpose: VDIC deinterlacer subdevice supporting two pipelines: direct CSI->VDIC high-motion path and indirect memory-fed three-field path using IDMAC channels.
- Key symbols: `struct vdic_priv` tracks active input pad, IPU VDI/IDMAC resources, current buffers for indirect mode, sink/source routing, pad formats, frame intervals, optional input video node, and motion control. `struct vdic_pipeline_ops` abstracts direct vs indirect setup/start/stop.
- Streaming model: `vdic_start()` acquires VDI/IDMAC resources, configures VDI geometry/motion, selects direct or indirect ops, and enables the block; `vdic_stop()` reverses that. Direct mode links CSI FSU channels and requires `HIGH_MOTION`; indirect mode programs three VDIC input channels.
- Negotiation/control: only YUV IPU formats are exposed. Sink pads require interlaced input; source pad always outputs progressive. `V4L2_CID_DEINTERLACING_MODE` is the sole control and is immutable while streaming.
- Dependencies/integration: registered as an internal synchronous subdevice and linked between CSI and PRP. The IDMAC sink path expects an associated `imx_media_video_dev *vdev`, but this file only references it; setup of that video node is outside the visible snippet.
- Risks/study notes: indirect-path buffer management is only partially visible here; current/previous input buffer fields are prepared but not consumed in this file fragment. Direct-pipeline validity is enforced in `vdic_link_validate()`, so graph link choice alters allowed control values.
