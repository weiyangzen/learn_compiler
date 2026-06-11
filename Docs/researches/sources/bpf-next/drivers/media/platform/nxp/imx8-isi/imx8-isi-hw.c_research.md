# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-hw.c

Source group: `group-002193-b775997225d0`
Grouped report: `Docs/researches/groups/group-002193-b775997225d0_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-hw.c`

- Purpose: low-level ISI channel programming for buffers, scaling, crop, CSC, flip/alpha, IRQ control, channel reset, and resource/chaining management.
- Important symbols: `mxc_isi_channel_set_inbuf()` / `set_outbuf()` program DMA addresses including 36-bit extensions; `mxc_isi_channel_config()` composes scale/crop/CSC/control state; `mxc_isi_channel_acquire()` and `mxc_isi_channel_chain()` manage scarce per-channel resources; `mxc_isi_channel_enable()` / `disable()` wrap IRQ and channel enablement.
- Dependencies: direct MMIO via `imx8-isi-regs.h`, platform-data quirks from `mxc_isi_dev`, and higher-level callers in the missing `pipe`/`video`/`m2m` code.
- Integration role: this is the hardware backend behind the higher-level V4L2/media pipeline abstractions; other files compute policy, this one writes registers and arbitrates channel resources.
- Risks: CSC uses fixed coefficient tables with no visible per-stream colorimetry selection; `mxc_isi_channel_set_outbuf()` toggles load bits with XOR against current register state, which is hardware-specific and easy to misuse if callers are not serialized; scaling helpers assume validated non-zero target sizes from upper layers.
- Study notes: the channel “bypass” decision is purely “no scaling and no CSC”; line-buffer chaining is only implemented for wide-image support and always borrows resources from the next channel; the comment on `CHNL_IMG_CTRL_YCBCR_MODE` is important because it contradicts the documentation and explains a non-obvious hardware semantic.
