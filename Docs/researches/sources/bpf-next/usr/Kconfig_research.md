# Research: sources/bpf-next/usr/Kconfig

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/usr/Kconfig`
Kconfig for initramfs selection and compression. Important options are `INITRAMFS_SOURCE`, `INITRAMFS_FORCE`, root UID/GID remapping, decompressor support (`RD_*`), and the built-in compression choice; its integration role is purely build configuration for the early userspace image.
