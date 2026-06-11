# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/Makefile

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/Makefile`
Builds `sun8i-rotate.o` from `sun8i_rotate.o` and `sun8i_formats.o`. The split separates format catalog/lookup from driver execution and ioctl logic. Study note: userspace-visible format policy is centralized in `sun8i_formats.c`.
