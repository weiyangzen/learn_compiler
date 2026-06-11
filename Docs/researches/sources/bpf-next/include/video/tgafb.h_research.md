# Research: sources/bpf-next/include/video/tgafb.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/tgafb.h`
DEC 21030 TGA framebuffer hardware description with memory/register offsets, timing-field masks, RAMDAC register definitions for BT485/BT463/BT459, driver-private `tga_par`, and inline register/RAMDAC write helpers. Dependencies are generic device/MMIO accessors; integration is tight hardware programming from `tgafb`, and the main study risks are endianness/register side effects plus distinct handling paths for 8-plane vs 24-plane boards.
