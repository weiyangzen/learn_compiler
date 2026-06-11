# Research: sources/bpf-next/drivers/staging/media/imx/imx-media-csi.c

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-media-csi.c`
- Purpose: IPU CSI subdevice implementing format negotiation, crop/compose/downscale, frame skipping, and the direct CSI-to-memory capture path via SMFC/IDMAC.
- Key symbols: `struct csi_priv` carries pad formats, crop/compose rectangles, frame intervals, skip descriptor, active capture buffers, FIM, source/sink routing, CSI/SMFC/IDMAC handles, IRQ/timer state, and stream refcount.
- Capture path: `csi_idmac_start()` allocates an underrun DMA buffer, acquires SMFC/IDMAC resources, programs CPMEM via `csi_idmac_setup_channel()`, installs EOF/NFB4EOF IRQs, and starts a timeout timer. EOF IRQ advances double-buffered capture, timestamps/dones the completed vb2 buffer, and arms the next buffer from `imx_media_capture_device_next_buf()`.
- Negotiation/routing: `requires_passthrough()` decides whether CSI output stays in generic/raw bus format or is converted to IPU YUV/RGB formats. `csi_link_setup()` selects source subdev and whether output is to a video node (`IDMAC`) or downstream subdev (`VDIC`/`IC`). `csi_set_selection()` constrains crop and 1:1 vs 1:2 compose scaling.
- Dependencies/integration: bridges upstream sensor/CSI2/mux entities to either the capture video node created in `csi_registered()` or downstream internal IPU subdevices. Uses `imx_media_pipeline_subdev()`, FIM helpers, media-controller links, and low-level IPU CSI/SMFC/IDMAC APIs.
- Risks/study notes: a lot of correctness depends on IRQ/timer/stream-stop ordering; comments explicitly note hard hangs if CSI disable happens after IDMAC shutdown. BT.656/interlaced handling has several special cases, and frame skipping uses approximate pattern selection rather than arbitrary rational rates.
