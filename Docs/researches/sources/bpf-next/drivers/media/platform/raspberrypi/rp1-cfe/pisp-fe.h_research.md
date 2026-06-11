# Research: sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/pisp-fe.h

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/pisp-fe.h`
- Purpose: shared FE header exposing pad IDs, FE device state, and FE control APIs.
- Important symbols: `enum pisp_fe_pads`, `struct pisp_fe_device`, and exported validate/submit/start/stop/init helpers.
- Integration role: lets `cfe.c` treat FE as a subordinate processing block plus subdevice.
