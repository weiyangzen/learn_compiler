# Research: sources/bpf-next/drivers/media/platform/nuvoton/Makefile

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/nuvoton/Makefile`
Minimal Makefile binding `CONFIG_VIDEO_NPCM_VCD_ECE` to `npcm-video.o`. Integration role: entire driver is monolithic in one translation unit with register definitions in a separate header. Study note: there is no split object for ECE, so all optional compression support is compiled unconditionally and gated at runtime.
