# Research: sources/bpf-next/include/xen/interface/io/blkif.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/io/blkif.h`
Purpose: public block frontend/backend ABI for request, response, and ring layout. Important symbols are `BLKIF_OP_*`, `BLKIF_MAX_SEGMENTS_PER_REQUEST`, `struct blkif_request_*`, `struct blkif_response`, `DEFINE_RING_TYPES(blkif, ...)`, `VDISK_*`, and Xen virtual-disk major numbers; it depends on `ring.h`, `grant_table.h`, and `CONFIG_X86_32` for padding/layout. Risks/study notes: structs are `__packed__` and arch-padded for exact ABI offsets, advanced ops are XenStore-negotiated (`feature-barrier`, `feature-flush-cache`, discard, indirect segments, multi-queue), and indirect/multi-page ring support changes how grant refs are published.
