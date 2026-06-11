# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_dec.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_dec.c`
Implements the mem2mem `device_run` dispatcher: fetch source/destination buffers, apply request controls, populate a `cedrus_run` union from control payloads based on source pixelformat, copy metadata, program destination format, call codec `setup`, then arm watchdog and trigger decode. This is the integration bridge between V4L2 requests and codec-specific hardware programming. Risk areas are silent dependence on required controls being present, source-format switch expansion burden, and setup failure leading directly to job ավարտ with error.
