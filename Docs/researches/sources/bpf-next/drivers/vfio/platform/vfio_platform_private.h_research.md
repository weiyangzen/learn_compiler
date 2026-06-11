# Research: sources/bpf-next/drivers/vfio/platform/vfio_platform_private.h

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/platform/vfio_platform_private.h`
Purpose: private ABI/structure header for the platform VFIO stack. Important symbols are `vfio_platform_device`, `vfio_platform_region`, `vfio_platform_irq`, the 40-bit region-offset encoding macros, and the reset registration helpers `vfio_platform_register_reset` / `module_vfio_reset_handler`. Integration role: every platform binder/reset helper/common implementation depends on this contract. Study note: the offset-shift macros are userspace-visible via region offsets, so any change here would be ABI-sensitive.
