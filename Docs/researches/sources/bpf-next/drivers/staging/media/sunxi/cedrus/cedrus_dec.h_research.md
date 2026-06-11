# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_dec.h

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_dec.h`
Single-function header exporting `cedrus_device_run`. It exists to decouple the mem2mem dispatch entrypoint from `cedrus.c` and `cedrus_video.c`. No logic beyond interface declaration.
