# Research: sources/bpf-next/drivers/staging/media/imx/imx-media.h

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-media.h`
- Purpose: shared ABI/header for the i.MX media staging drivers, defining core structs, pad indices, group IDs, helper prototypes, and small inline adapters.
- Important definitions: pad enums for CSI/VDIC/PRP/PRPENCVF; `IMX_MEDIA_EOF_TIMEOUT`; `struct imx_media_pixfmt`, `imx_media_buffer`, `imx_media_video_dev`, `imx_media_dma_buf`, and the central `struct imx_media_dev`.
- Integration role: exposes the exported helper surface between modules, including capture/video-node registration, FIM hooks, OF discovery, internal-subdevice registration, CSC scaler lifecycle, graph traversal, and stream control.
- Configuration semantics: `enum imx_pixfmt_sel` encodes YUV/RGB/BAYER/IPU lookup filters; group-ID bit assignments drive topology naming, subdevice classification, and internal-link wiring.
- Study notes/risk: this header is the map for cross-file ownership. `imx_media_dev` contains both async-discovered and synchronously-created subdevices, which is the core architectural split to keep in mind when tracing initialization or teardown.
