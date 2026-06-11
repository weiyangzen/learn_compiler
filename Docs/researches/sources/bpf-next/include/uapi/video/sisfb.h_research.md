# Research: sources/bpf-next/include/uapi/video/sisfb.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/video/sisfb.h`
Purpose: public ioctl/flag ABI for the SiS framebuffer driver, including display mode flags, info struct, and control commands. Key items are `sisfb_info`, `sisfb_cmd`, and many `_IOR/_IOW/_IOWR` commands; study note: `VB_DISPLAY_MODE` references `SINGLE_MODE/MIRROR_MODE/DUALVIEW_MODE`, which are not defined in this snippet and looks fragile if included standalone.
