# Research: sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-cru.h

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-cru.h`
- Purpose: shared CRU types, public helper prototypes, and device-wide state definition.
- Important symbols: `struct rzg2l_cru_dev` aggregates reset/clock handles, media graph members, DMA queues, scratch buffer, buffer-slot tracking, and active `v4l2_pix_format`; `struct rzg2l_cru_ip_format` maps mbus codes to CSI-2 datatype, V4L2 pixel format, and `ICnDMR` settings.
- Dependencies/integration: ties together core/IP/video files and exposes variant hooks in `struct rzg2l_cru_info`.
- Risks: `buf_addr` is sized with `RZG2L_CRU_HW_BUFFER_DEFAULT`, while queueing logic elsewhere can use `num_buf`/`RZG2L_CRU_HW_BUFFER_MAX`; this makes buffer-count assumptions worth checking in unseen callers.
- Study notes: this header is the architecture map for the CRU subset; read it before the `.c` files.
