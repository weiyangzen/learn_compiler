# Research: sources/bpf-next/include/video/kyro.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/kyro.h`
Purpose: private state and ioctl ABI definitions for the Kyro framebuffer driver. Important symbols are `struct kyrofb_info` for register base, timing values, palette, depth, and WC cookie, plus the `KYRO_IOCTL_*` constants and three user-facing payload structs for overlay and mode setup. Integration is split between in-kernel mode/overlay programming and a user-kernel ioctl contract; risks are ABI rigidity, plain `int`/`u32` fields with no versioning or padding strategy, and typoed field names like `xOrgin`/`yOrgin` that become part of the interface once exposed. Study note: treat the ioctl structs as stable UAPI even though this is a driver-private-looking header.
