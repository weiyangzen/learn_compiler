# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-cx2584x-v4l.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-cx2584x-v4l.c`
**Purpose:** Board-routing adapter for CX25840-family combined video/audio subdevices. **Key symbols/config:** multiple `routing_scheme_*` tables for Hauppauge, GotView, AV400, and 160xxx devices; `pvr2_cx25840_subdev_update()`. **Deps/integration:** translates abstract pvrusb2 input IDs into chip-specific `enum cx25840_video_input` and `enum cx25840_audio_input`, then calls subdevice `video->s_routing` and `audio->s_routing`. **Risks:** per-board tables are sparse and easy to mismatch with device descriptors; direct op dereferences assume chip ops exist. **Study notes:** the routing scheme ID from `pvrusb2-devattr.h` is the link between device descriptors and these tables.
