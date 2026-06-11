# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtvfb.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtvfb.c`
- Purpose: framebuffer driver exposing cx23415 OSD memory as `/dev/fb`, including mode setting, OSD geometry, palette/blanking, direct writes, and DMA-based OSD uploads.
- Important symbols: module params (`osd_*`, `force_pat`, `debug`); `struct osd_info`; firmware helpers `ivtvfb_get_framebuffer`, `ivtvfb_get_osd_coords`, `ivtvfb_set_osd_coords`; DMA path `ivtvfb_prep_dec_dma_to_device`, `ivtvfb_prep_frame`; fb ops `ivtvfb_write`, `ivtvfb_ioctl`, `ivtvfb_set_par`, `ivtvfb_pan_display`, `ivtvfb_blank`; init/cleanup `ivtvfb_init_card`, `ivtvfb_callback_init`, `ivtvfb_callback_cleanup`.
- Dependencies: ivtv firmware mailbox, UDMA, direct decoder registers, Linux fbdev core, PAT/write-combine handling, and YUV subsystem for OSD tracking.
- Integration role: adds overlay/framebuffer capabilities on top of the ivtv decoder and feeds OSD visibility/pan data back into YUV scaling logic.
- Risks: large amount of direct register programming and geometry validation; hardcodes OSD buffer size to a conservative constant after querying firmware; userspace DMA path requires strict alignment/pinning behavior; fbdev path depends on ivtv core already being initialized.
- Study notes: important bridge between traditional framebuffer APIs and the ivtv decoder/overlay engine; it also upgrades stream device caps to include `V4L2_CAP_VIDEO_OUTPUT_OVERLAY`.
