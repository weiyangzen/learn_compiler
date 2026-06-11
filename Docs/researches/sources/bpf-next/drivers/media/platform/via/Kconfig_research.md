# Research: sources/bpf-next/drivers/media/platform/via/Kconfig

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/via/Kconfig`
Purpose: Kconfig entry for the VIA Chrome9 camera controller driver.

Important symbols/configuration: `VIDEO_VIA_CAMERA` is tristate, depends on `V4L_PLATFORM_DRIVERS`, `FB_VIA`, and `VIDEO_DEV`, and selects `VIDEOBUF2_DMA_SG` plus `VIDEO_OV7670` when camera sensors are enabled.

Dependencies/integration: this is the build-time gate for `via-camera.o`; it documents the expected sensor (`ov7670`) and framebuffer dependency (`viafb`).

Risks/study notes: the dependency on `FB_VIA` means the camera driver is tightly coupled to the VIA framebuffer stack rather than a standalone media device.
