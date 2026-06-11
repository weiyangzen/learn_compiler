# Research: sources/bpf-next/drivers/media/i2c/vgxy61.c

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/i2c/vgxy61.c`
Another ST global-shutter sensor family driver (VG5661/VG5761) with more complex firmware-patch loading, HDR/exposure math, multi-format monochrome RAW output, and CSI lane remapping/polarity encoding. Core symbols are `patch_array`, `struct vgxy61_dev`, per-sensor mode tables, `vgxy61_update_exposure`/`vgxy61_get_expo_long_max`, `vgxy61_update_hdr`, `vgxy61_check_bw`, and `vgxy61_tx_from_ep`; controls cover gain, exposure, HDR mode, pattern, flips, vblank, and pixel rate. Integration role is a V4L2 async sensor subdev that powers on, detects cut revision, applies firmware/configuration, then streams with runtime PM; risks are opaque firmware blob dependence, intricate HDR “rule of thumb” constraints, bandwidth validation assumptions, and state spread between cached fields and hardware. Study notes: follow `probe`, `power_on`, `patch`, `configure`, then `set_fmt`/`s_ctrl`/`stream_enable` interactions.
