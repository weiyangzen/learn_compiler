# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-uncompress.c

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-uncompress.c`
- Purpose: decompression frontend called after frame capture completes, converting stored raw/compressed frame data into the buffer returned to userspace.
- Important symbols: `pwc_decompress()` handles three cases: raw passthrough (`V4L2_PIX_FMT_PWC1/PWC2`), uncompressed YUV byte shuffling (`vbandlength == 0`), and compressed codec2/3 decompression via `pwc_dec23_decompress()`.
- Dependencies: vb2 buffer helpers, codec init/output state from `pwc.h`, `pwc-dec1.h`, `pwc-dec23.h`.
- Integration role: bridge between transport-layer frame assembly in `pwc-if.c` and userspace-visible pixel buffers.
- Risks: codec1 compressed streams explicitly fail with `-ENXIO`; uncompressed conversion relies on exact packed source layout and uses typed pointer casting heavily.
- Study notes: payload sizing is set here with `vb2_set_plane_payload()`, so userspace-visible buffer lengths are finalized at decompression time.
