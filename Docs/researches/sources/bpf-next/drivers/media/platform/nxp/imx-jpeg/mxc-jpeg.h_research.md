# Research: sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg.h

Source group: `group-002192-356d584e3a95`
Grouped report: `Docs/researches/groups/group-002192-356d584e3a95_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg.h`
- **Purpose:** Shared internal definitions for the i.MX JPEG driver: limits, format metadata, descriptor layout, queue/context/device structs, encoder-op abstraction, and on-wire JPEG marker structs used for patching config streams and parsed headers.
- **Important symbols/config:** `struct mxc_jpeg_fmt` models raw/JPEG capabilities including subsampling, plane counts, precision, and alignment; `struct mxc_jpeg_desc` is the packed hardware descriptor ABI; `struct mxc_jpeg_ctx`, `struct mxc_jpeg_slot_data`, and `struct mxc_jpeg_dev` define runtime ownership; constants such as `MXC_JPEG_MAX_WIDTH/HEIGHT`, `MAX_CFG_STREAM`, and `ADDR_ALIGNMENT` drive validation.
- **Dependencies:** Used by both the hardware-helper and main driver files; depends on V4L2 control/device/fh headers.
- **Integration role:** Establishes the core data model the driver operates on, especially the separation between queue-visible dimensions and hardware-adjusted aligned dimensions.
- **Risks:** `struct mxc_jpeg_slot_data` mixes DMA addresses, sizes, and CPU pointers; the `cfg_dec_size` type choice is odd and can obscure size-vs-address reasoning. The packed marker structs (`mxc_jpeg_sof`, `mxc_jpeg_sos`) are directly overlaid onto stream data, so endian fixups must remain exact.
- **Study notes:** The comments on `mxc_jpeg_fmt` and `mxc_jpeg_enc_ops` explain most of the main driver’s branching behavior.
