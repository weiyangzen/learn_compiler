# Research: sources/bpf-next/include/uapi/linux/misc/bcm_vk.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/misc/bcm_vk.h`
- Purpose: UAPI for Broadcom Valkyrie device control: image loading, reset, and firmware-status register definitions.
- Important symbols/deps: `struct vk_image`, `struct vk_reset`, IOCTLs `VK_IOCTL_LOAD_IMAGE` and `VK_IOCTL_RESET`, plus BAR offsets and many `VK_FWSTS_*` status bits.
- Integration/risk/study notes: This mixes ioctl ABI with MMIO-visible firmware state definitions; userspace likely coordinates file-based image loading with polled firmware readiness bits; study the reset-reason nibble and `VK_FWSTS_READY` aggregate when reasoning about lifecycle.
