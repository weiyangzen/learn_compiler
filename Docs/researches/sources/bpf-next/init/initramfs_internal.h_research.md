# Research: sources/bpf-next/init/initramfs_internal.h

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/init/initramfs_internal.h`
- Purpose: tiny internal interface for initramfs code/tests.
- Important symbols: declares `unpack_to_rootfs()` and fixes `CPIO_HDRLEN` at `110`, the ASCII `newc` header size used by parser and tests.
- Integration: shared by `initramfs.c` and its KUnit suite; not an external API.
