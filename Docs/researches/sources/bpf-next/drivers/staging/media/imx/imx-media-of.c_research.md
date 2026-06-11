# Research: sources/bpf-next/drivers/staging/media/imx/imx-media-of.c

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-media-of.c`
- Purpose: minimal OF parser that seeds the async notifier with CSI subdevice fwnodes referenced from the media root node’s `"ports"` phandle list.
- Key symbols: `imx_media_of_add_csi()` validates availability and calls `v4l2_async_nf_add_fwnode()`; `imx_media_add_of_subdevs()` iterates phandle entries until exhaustion.
- Dependencies/integration: consumed by the top-level `imx-media` probe before notifier registration. The parser does not instantiate devices; it only tells V4L2 async code which subdevices to wait for.
- Risks/study notes: only `"ports"` phandles are considered, so DT wiring must match that expectation. `-ENODEV` and `-EEXIST` are treated as non-fatal skips, which can hide duplicate or disabled entries during bring-up.
