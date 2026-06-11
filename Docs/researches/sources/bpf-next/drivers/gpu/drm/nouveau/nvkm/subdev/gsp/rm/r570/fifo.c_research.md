# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/fifo.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/fifo.c`
- Purpose: r570 FIFO/channel backend, including RM channel allocation, RC event handling, constructed-falcon context sizing, and RM-engine translation.
- Important symbols: `r570_chan_alloc`, `r570_fifo_rc_triggered`, `r570_fifo_ectx_size`, `r570_fifo_xlat_rm_engine_type`, table `r570_fifo`.
- Dependencies: FIFO/MMU/runlist internals, `nvrm/fifo.h`, `nvrm/engine.h`, `nvhw/drf.h`, shared `r535_fifo_rc_chid`.
- Integration role: fills the `.fifo` API for r570 and is central to channel creation and per-engine RM metadata interpretation.
- Risks: many packed flag fields and address-space codes are written manually; engine translation table references engine enum values beyond the visible r535 header, so generation/header mismatch is a major maintenance hazard.
- Study notes: `CHID_PER_USERD` and the derived USERD index/page fields encode RM’s channel-to-USERD packing policy; `ectx_size` walks RM-constructed falcon info to size per-engine context buffers.
