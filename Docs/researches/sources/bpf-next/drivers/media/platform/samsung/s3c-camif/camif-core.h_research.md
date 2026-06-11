# Research: sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-core.h

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-core.h`
- Purpose: shared ABI for the CAMIF driver internals: constants, state bits, format/scaler/frame/device structs, queue helpers, and cross-file prototypes.
- Important symbols: `struct camif_dev`, `struct camif_vp`, `struct camif_fmt`, `struct camif_scaler`, `struct camif_buffer`, `ST_VP_*`, `FMT_FL_*`, `VP_CODEC/VP_PREVIEW`, `CAMIF_SD_PAD_*`.
- Dependencies/integration: included by both control-path and register-path files; also pulls in media/V4L2 and Samsung platform interface headers.
- Risks/study notes: inline queue helpers directly mutate `active_buffers` and assume caller-side locking/emptiness checks. `rotation` exists in `camif_vp`, but visible code uses it only for scaler math and target size swapping, so rotation support looks partial from this subset.
