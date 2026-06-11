# Research: sources/bpf-next/include/uapi/linux/cdrom.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/cdrom.h`
Large historical UAPI for generic CD-ROM/DVD control, mixing ioctl numbers, transport command constants, sector geometry constants, data structures for TOC/audio/packet I/O, DVD auth/structure exchange, feature descriptors, and sense/media-status layouts. Important symbols include the `CDROM*` and `DVD_*` ioctls, generic packet command opcodes (`GPCMD_*`), structs like `cdrom_tocentry`, `cdrom_generic_command`, `dvd_authinfo`, `request_sense`, and many bitfield-rich MMC/MMC-like descriptors. Dependencies are `linux/types.h` and `asm/byteorder.h`; integration spans userspace media players, ripping/burning tools, drive utilities, and low-level SCSI/MMC passthrough. Risks are substantial: this header mixes old and new ABIs, native pointers and `__user` pointers, endian-conditioned bitfields, legacy/deprecated interfaces, and many variable semantics documented only in comments.
